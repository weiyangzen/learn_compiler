# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/debug.c

## Purpose
This file implements the qtnfmac debugfs helpers used by bus-specific code to publish diagnostic counters and parameters.

## Important APIs/Data Structures
The exported functions are `qtnf_debugfs_init`, `qtnf_debugfs_remove`, and `qtnf_debugfs_add_entry`. The functions operate on `struct qtnf_bus`, specifically its debugfs directory pointer, and use kernel debugfs helpers such as `debugfs_create_dir`, `debugfs_remove_recursive`, and `debugfs_create_devm_seqfile`.

## Control Flow
Initialization creates a per-bus directory below the module-level debugfs root returned by `qtnf_get_debugfs_dir` and stores it in `bus->dbg_dir`. Removal recursively deletes that directory and clears the pointer. Adding an entry creates a device-managed seqfile entry in the bus directory when the directory exists; the callback passed by bus code is invoked when the debugfs file is read.

## Dependencies
The file is compiled only for the debugfs-enabled implementation path. It depends on `debug.h`, `core.h` for `qtnf_get_debugfs_dir`, and `bus.h` for `struct qtnf_bus`. It also depends on the kernel debugfs and seq_file APIs.

## Integration Points
`pcie.c` initializes bus debugfs after core attach and adds generic PCIe entries such as MPS, MSI state, and shared-memory IPC stats. `pearl_pcie.c` and `topaz_pcie.c` add chip-specific IRQ, descriptor, HDP, and packet statistics after firmware boot. `core.c` owns the top-level qtnfmac debugfs directory.

## Risks
Debugfs is optional, so callers must tolerate no-op implementations when `CONFIG_DEBUG_FS` is disabled. Entry creation silently does nothing if `bus->dbg_dir` is absent, which is safe but can hide diagnostics during failed bringup. Callbacks must not assume device state remains alive unless debugfs removal is ordered before bus-private data release.

## Test/Build Signals
Build once with `CONFIG_DEBUG_FS=y` to compile this implementation and once without it to exercise the inline stubs in `debug.h`. Runtime signals are presence of per-card debugfs directories and readable files for generic PCIe and chip-specific counters. Remove/unbind tests should confirm entries disappear before bus memory is freed.
