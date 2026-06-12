# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_debugfs.c

## Purpose
- Adds a small debugfs surface exposing Nitrox firmware version strings, device identity/capacity, and request statistics.

## Important APIs/Data Structures
- `firmware_show()`, `device_show()`, and `stats_show()` emit human-readable state from `struct nitrox_device`.
- `DEFINE_SHOW_ATTRIBUTE(...)` generates file operations for the three views.
- `nitrox_debugfs_init()` creates the directory and files; `nitrox_debugfs_exit()` removes them.

## Control Flow
- Initialization creates a top-level directory named after `KBUILD_MODNAME` and three read-only files.
- Reads route through the seq_file callbacks and pull values directly from `ndev->hw` and `ndev->stats`.
- Exit removes the full subtree recursively.

## Dependencies
- Uses Linux `seq_file` and `debugfs` APIs plus `nitrox_dev.h` and `nitrox_csr.h`.

## Integration Points
- Compiled only when `CONFIG_DEBUG_FS` is enabled via the Nitrox Makefile.
- Expected to be called by the main Nitrox device lifecycle, not shown in this subset.

## Risks
- The directory name is global rather than per-device, so multiple devices could contend for the same debugfs path depending on surrounding lifecycle code.
- The firmware view prints only two firmware slots explicitly, even though hardware state allocates more version entries.

## Test/Build Signals
- Build signal: only present when debugfs support is enabled.
- Runtime signal: successful device init with debugfs enabled should create readable `firmware`, `device`, and `stats` files under the Nitrox debugfs directory.
