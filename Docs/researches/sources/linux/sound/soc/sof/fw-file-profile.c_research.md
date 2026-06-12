# Research: sources/linux/sound/soc/sof/fw-file-profile.c

## Purpose
Selects and validates SOF firmware, firmware library, topology paths, filenames, and IPC type fallback profiles.

## Important APIs/Data Structures
Exports `sof_create_ipc_file_profile()`. Uses `struct sof_loadable_file_profile`, `struct sof_dev_desc`, firmware magic values `SOF_EXT_MAN_MAGIC_NUMBER` and `SOF_EXT_MAN4_MAGIC_NUMBER`, and `enum sof_ipc_type`.

## Control Flow
For a requested IPC type, the code builds output paths from module overrides, postfixes, or descriptor defaults. Generic loader platforms test firmware files and compare magic to IPC type; topology files are also probed unless dummy. On failure, fallback scans supported IPC types from newest or older-only depending on config.

## Dependencies
Depends on Linux firmware request APIs, SOF descriptor defaults, IPC type masks, and SOF core-selected topology filename.

## Integration Points
Called from `sof_select_ipc_and_paths()` in core probe before firmware load and debugfs profile exposure.

## Risks
Custom firmware path/name can adjust IPC type based on file magic, potentially requiring ops reinitialization. Missing topology or firmware produces verbose but fatal probe failure.

## Test/Build Signals
Runtime logs print selected firmware/topology profile or supported defaults when files are missing.
