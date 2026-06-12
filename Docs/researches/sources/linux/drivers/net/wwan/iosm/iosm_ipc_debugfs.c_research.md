# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_debugfs.c

## Purpose
`iosm_ipc_debugfs.c` initializes and tears down IOSM debugfs integration under the WWAN debugfs directory, including trace-channel setup.

## Important APIs and Data Structures
The public functions are `ipc_debugfs_init(struct iosm_imem *ipc_imem)` and `ipc_debugfs_deinit(struct iosm_imem *ipc_imem)`. They operate on fields in `struct iosm_imem`: `debugfs_wwan_dir`, `debugfs_dir`, and `trace`.

## Control Flow
Initialization obtains the per-WWAN debugfs directory with `wwan_get_debugfs_dir()`, creates an IOSM module-named directory under it with `debugfs_create_dir()`, and starts tracing via `ipc_trace_init()`. If trace setup fails, it logs a warning but leaves the debugfs directory path initialized. Deinit reverses this by deinitializing trace, recursively removing the IOSM debugfs directory, and releasing the WWAN debugfs directory.

## Dependencies
The file includes Linux debugfs and WWAN headers plus IOSM memory, trace, and debugfs headers. It is built only when `CONFIG_WWAN_DEBUGFS` is enabled by the IOSM Makefile.

## Integration Points
`iosm_ipc_debugfs.h` declares these functions for debugfs builds and provides no-op stubs otherwise. The IOSM module Makefile conditionally links this file with `iosm_ipc_trace.o`, so trace symbols are expected only in debugfs configurations.

## Risks
The init path does not unwind the WWAN debugfs directory if `ipc_trace_init()` fails; deinit must still be called later to release resources. Null handling depends on lower debugfs and trace helpers tolerating null pointers. Directory naming uses `KBUILD_MODNAME`, so module renames affect debugfs paths.

## Test/Build Signals
Build validation should cover `CONFIG_WWAN_DEBUGFS=y` and `n`. Runtime signals include debugfs directory creation under the WWAN device directory, trace channel availability when trace init succeeds, warning-only behavior when trace init fails, and clean recursive removal on driver unload.
