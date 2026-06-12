# Research: sources/linux/drivers/net/wireless/broadcom/b43/debugfs.c

## Purpose
This file implements the optional B43 debugfs interface. It exposes controlled read/write files for SHM and MMIO access, TX status history, manual controller restart, G-PHY LO calibration inspection, and dynamic debug feature toggles.

## Important APIs and Data Structures
The global root is `rootdir`. `struct b43_debugfs_fops` maps each debugfs file to B43-specific read/write callbacks and a `struct b43_dfs_file` offset inside `struct b43_dfsentry`. Major callbacks include `shm16read__*`, `shm16write__write_file`, `shm32read__*`, `mmio16read__*`, `mmio16write__write_file`, `mmio32read__*`, `txstat_read_file`, `restart_write_file`, and `loctls_read_file`.

Public functions are `b43_debug`, `b43_debugfs_init`, `b43_debugfs_exit`, `b43_debugfs_add_device`, `b43_debugfs_remove_device`, and `b43_debugfs_log_txstat`.

## Control Flow
Module-level debugfs initialization creates the B43 root directory. Per-device addition allocates a `b43_dfsentry`, allocates a circular TX-status log, initializes invalid cached addresses, creates debugfs files, and adds bool files for dynamic debug flags. Read calls lock `wl->mutex`, verify device initialization, lazily allocate a 16 KiB buffer, run the file-specific reader once, and serve the cached buffer through `simple_read_from_buffer`. Write calls lock the same mutex, copy a page-sized user buffer, and run the file-specific writer.

## Dependencies
The file depends on debugfs, VFS file operations, user-copy helpers, B43 core state, B43 SHM/MMIO helpers, DMA status structures, TX status structures, and G-PHY LO structures. It is only built when `CONFIG_B43_DEBUG` selects `debugfs.o`.

## Integration Points
`b43_debug` is used by other B43 files to gate dynamic debug behavior. `b43_debugfs_log_txstat` is called from TX status handling. The LO report integrates with the G-PHY LO calibration state. The restart file calls `b43_controller_restart`.

## Risks
The interface intentionally permits privileged SHM and MMIO reads/writes, so misuse can disturb hardware state. The read path caches one generated buffer per file until EOF, requiring careful cleanup on partial reads. The file contains duplicated source tokens in the visible read/MMIO area, so build validation is important for this snapshot. Dynamic debug toggles can raise global verbosity and affect runtime cost.

## Test and Build Signals
Build requires `CONFIG_B43_DEBUG=y`. Runtime signals include creation of `/sys/kernel/debug/b43/<wiphy>/` files, correct rejection of invalid addresses or uninitialized devices, TX status log rotation, dynamic debug bool files affecting `b43_debug`, and clean removal of per-device debugfs directories.
