# Research: sources/linux/drivers/hwtracing/intel_th/debug.c

## Purpose
`debug.c` provides the optional Intel TH debugfs root directory. It is intentionally small: the core uses it only to create and remove a shared `intel_th` debugfs directory when `CONFIG_INTEL_TH_DEBUG` is enabled.

## Important APIs/data structures
- `struct dentry *intel_th_dbg` is the exported debugfs root pointer for other Intel TH code.
- `intel_th_debug_init()` calls `debugfs_create_dir("intel_th", NULL)` and normalizes error pointers to `NULL`.
- `intel_th_debug_done()` removes the root dentry and clears the global pointer.

## Control flow
`intel_th_init()` in `core.c` calls `intel_th_debug_init()` before registering the `intel_th` bus. Module exit calls `intel_th_debug_done()` before unregistering the bus. No per-device debugfs nodes are created here; this file only establishes a top-level namespace.

## Dependencies
It depends on Linux debugfs, device types, and local Intel TH headers. The declarations are gated by `debug.h`, so this implementation only participates when the debug config selects it.

## Integration points
Other Intel TH files can use `intel_th_dbg` as a parent for their own debugfs entries under `/sys/kernel/debug/intel_th`. The core owns lifecycle ordering, avoiding users having to create a root directory independently.

## Risks
Debugfs creation is best-effort. If the directory cannot be created, `intel_th_dbg` is `NULL`, so consumers must tolerate a missing parent. There is no synchronization around the global dentry; callers rely on module lifecycle and debugfs removal semantics.

## Test/build signals
With `CONFIG_INTEL_TH_DEBUG=y`, building this object should resolve `intel_th_debug_init()`/`done()` and expose a debugfs directory after module/core initialization. With the config disabled, `debug.h` provides no-op inline functions and this object should not be required.
