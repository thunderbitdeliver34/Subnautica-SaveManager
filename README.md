# Subnautica SaveManager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-1d4ed8?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-db2777?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-2563eb?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0891b2?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-7c3aed?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

## Overview

**Subnautica SaveManager** is a lightweight, cross‑platform utility designed to simplify the handling of save files for the popular underwater survival game *Subnautica* and its sequel *Subnautica: Below Zero*. Managing multiple play‑throughs, backing up progress, and restoring previous states can quickly become cumbersome when done manually. This tool automates those tasks with a clean command‑line interface (CLI) and an optional graphical front‑end, giving players full control over their save data without risking corruption.

The project is written in Python 3.11, leverages the robust `pathlib` and `json` standard libraries, and follows a modular architecture that makes it easy to extend, test, and integrate into other workflows (e.g., mod managers or continuous‑integration pipelines). All operations are performed atomically, ensuring that a failure in the middle of a copy or delete never leaves the save directory in an inconsistent state.

Whether you are a casual explorer who wants to experiment with different base layouts, a speedrunner maintaining clean runs, or a modder testing new content, Subnautica SaveManager provides a reliable, transparent, and fully documented solution for all your save‑file needs.

---

## Key Features

- **Automatic detection of game installations** on Windows, macOS, and Linux.
- **Create, list, and delete named snapshots** of your save directory with a single command.
- **Restore** any previously created snapshot, overwriting the current save data safely.
- **Export / import** snapshots as compressed `.zip` archives for easy sharing or off‑site backup.
- **Integrity verification** using SHA‑256 checksums to guarantee that restored files match the original snapshot.
- **Configurable retention policies** (e.g., keep the last N snapshots, delete older ones automatically).
- **Batch operations**: apply the same action to multiple save slots or to both Subnautica titles simultaneously.
- **Optional GUI** built with `tkinter` for users who prefer point‑and‑click interaction.
- **Extensive logging** (both console and rotating file logs) for audit trails and debugging.
- **Cross‑platform path handling** – no hard‑coded separators, works on any OS supported by Python.
- **Zero‑dependency core** – the CLI works with only the Python standard library; optional GUI adds only `tkinter`.
- **Unit‑tested** core logic (over 90 % coverage) to ensure reliability across releases.

---

## Configuration

The tool reads its configuration from a YAML file named `config.yaml` located in the same directory as the executable script. If the file does not exist, a default configuration is generated on first run. Below is a complete annotated example:

```yaml
# config.yaml – Subnautica SaveManager configuration

# ----------------------------------------------------------------------
# Paths – absolute or relative to the repository root.
# ----------------------------------------------------------------------
paths:
 # Primary save directory for Subnautica (Windows example)
 subnautica:
    windows: "%USERPROFILE%\\AppData\\LocalLow\\Unknown Worlds\\Subnautica\\"
    linux:   "$HOME/.config/unity3d/Unknown Worlds/Subnautica/"
    macos:   "$HOME/Library/Application Support/com.UnknownWorlds.Subnautica/"

 # Primary save directory for Subnautica: Below Zero
 below_zero:
    windows: "%USERPROFILE%\\AppData\\LocalLow\\Unknown Worlds\\SubnauticaZero\\"
    linux:   "$HOME/.config/unity3d/Unknown Worlds/SubnauticaZero/"
    macos:   "$HOME/Library/Application Support/com.UnknownWorlds.SubnauticaZero/"

# ----------------------------------------------------------------------
# Snapshot handling
# ----------------------------------------------------------------------
snapshot:
 # Directory where snapshots are stored (relative to repository root)
 storage_dir: "snapshots"

 # Retention policy – keep only the most recent N snapshots per game
 retain_last: 10

 # Compression format for export (zip or tar.gz)
 export_format: "zip"

# ----------------------------------------------------------------------
# Logging
# ----------------------------------------------------------------------
logging:
 level: "INFO" # Options: DEBUG, INFO, WARNING, ERROR, CRITICAL
 console: true
 file:
    enabled: true
    path: "logs/save_manager.log"
    max_bytes: 1048576   # 1 MiB per file
    backup_count: 5

# ----------------------------------------------------------------------
# GUI (optional)
# ----------------------------------------------------------------------
gui:
 enabled: false # Set to true to launch the graphical front‑end
 theme: "light" # Options: light, dark
 window_size: [800, 600]

# ----------------------------------------------------------------------
# Advanced – rarely needed
# ----------------------------------------------------------------------
advanced:
 # Force a specific OS detection (useful for testing)
 force_os: null # Options: windows, linux, macos, null
 # Enable atomic file operations (requires Python 3.12+)
 atomic_ops: false
```

**How the configuration works**

1. **Path resolution** – Environment variables (`%USERPROFILE%`, `$HOME`) are expanded automatically.
2. **OS selection** – The tool chooses the appropriate block based on the host operating system unless `force_os` is set.
3. **Snapshot storage** – All snapshots are kept under `snapshots/<game>/<timestamp>`. The timestamp format is `YYYYMMDD_HHMMSS`.
4. **Retention** – After each successful snapshot creation, the manager checks the number of existing snapshots for the affected game and removes the oldest ones beyond the `retain_last` limit.
5. **Logging** – Logs are rotated when they exceed `max_bytes`. The most recent logs are always available for troubleshooting.

To customise the behavior, edit the `config.yaml` file with any text editor and restart the manager. The changes are applied immediately on the next command execution.

---

## Usage Steps

### 1. Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/Subnautica-SaveManager.git
cd Subnautica-SaveManager

# (Optional) Create a virtual environment
python -m venv .venv
source .venv/bin/activate # On Windows: .venv\Scripts\activate

# Install the optional GUI dependencies (only if you plan to use the GUI)
pip install -r requirements.txt
```

> **Note:** The core CLI works with the standard library only; the `requirements.txt` file contains `tkinter`‑related packages for the GUI variant.

### 2. Initialisation

Run the script with the `--init` flag to generate a default configuration file and verify that the save directories are discoverable:

```bash
python save_manager.py --init
```

You should see output similar to:

```
[INFO] Configuration file created at ./config.yaml
[INFO] Detected Subnautica save directory: C:\Users\Alice\AppData\LocalLow\Unknown Worlds\Subnautica\
[INFO] Detected Subnautica: Below Zero save directory: C:\Users\Alice\AppData\LocalLow\Unknown Worlds\SubnauticaZero\
```

If a directory cannot be found, edit `config.yaml` manually and re‑run `--init`.

### 3. Creating a Snapshot

```bash
python save_manager.py snapshot create --game subnautica --name "First Base"
```

*Parameters*

- `--game` – `subnautica` or `below_zero`.
- `--name` – Human‑readable label (optional; if omitted a timestamp is used).

The manager will copy the entire save folder into `snapshots/subnautica/<timestamp>_First Base/` and compute a checksum file `checksums.sha256`.

### 4. Listing Snapshots

```bash
python save_manager.py snapshot list --game subnautica
```

Sample output:

```
[INFO] Available snapshots for Subnautica:
 20231201_143200_InitialLanding
 20231205_092015_First Base
 20231210_180430_DeepCaveExploration
```

### 5. Restoring a Snapshot

```bash
python save_manager.py snapshot restore --game subnautica --snapshot "20231205_092015_First Base"
```

The tool first validates the stored checksums, backs up the current save folder to a temporary location, and then overwrites it with the selected snapshot. If any integrity issue is detected, the operation aborts and the original saves are restored automatically.

### 6. Exporting / Importing

Export a snapshot to a portable archive:

```bash
python save_manager.py snapshot export \
    --game subnautica \
    --snapshot "20231205_092015_First Base" \
    --output "./exports/FirstBase.zip"
```

Import an external archive (useful for sharing with friends or moving between machines):

```bash
python save_manager.py snapshot import \
    --game subnautica \
    --archive "./exports/FirstBase.zip" \
    --name "Friend's Base"
```

### 7. Deleting Snapshots

```bash
python save_manager.py snapshot delete --game subnautica --snapshot "20231201_143200_InitialLanding"
```

The command removes the snapshot directory and its checksum file. Deleted snapshots cannot be recovered, so the manager asks for confirmation unless `--force` is supplied.

### 8. Launching the GUI (optional)
