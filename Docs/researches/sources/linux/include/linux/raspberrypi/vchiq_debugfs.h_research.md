# Research: sources/linux/include/linux/raspberrypi/vchiq_debugfs.h

## Purpose
This header declares VCHIQ debugfs support for exposing core and per-instance diagnostic state.

## Important APIs/data structures
`struct vchiq_debugfs_node` stores the debugfs `dentry` for a VCHIQ object. APIs are `vchiq_debugfs_init()`, `vchiq_debugfs_deinit()`, `vchiq_debugfs_add_instance()`, and `vchiq_debugfs_remove_instance()`.

## Control flow
Core initialization calls `vchiq_debugfs_init()` with the VCHIQ state. When user/kernel instances are created, they are added to debugfs; when destroyed, they are removed. Driver teardown calls `vchiq_debugfs_deinit()`.

## Dependencies
The header forward-declares `vchiq_state` and `vchiq_instance`; it assumes debugfs `struct dentry` is visible to implementation code. It is included by ARM-side VCHIQ state definitions.

## Integration points
It integrates VCHIQ runtime state with kernel debugfs, allowing instance-level diagnostics to be attached to `struct vchiq_instance` through `vchiq_debugfs_node`.

## Risks
Debugfs lifetime must follow instance and global state lifetime to avoid stale dentries. The header has no config stubs, so implementation or build files must handle debugfs availability consistently.

## Test/build signals
Signals include VCHIQ builds with debugfs support, creation/removal of global debugfs directories, per-instance debugfs entries appearing and disappearing with client lifecycle, and clean teardown during module unload or driver removal.
