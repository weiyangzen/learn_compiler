# Research: sources/linux/drivers/dma/idxd/debugfs.c

## Purpose
This file adds debugfs support for the IDXD subsystem, primarily exposing the hardware event log (EVL) and creating a per-device debugfs directory under a module-level root.

## Important APIs/data structures
- Global root: `idxd_debugfs_dir`.
- Event-log rendering helpers: `dump_event_entry`, `debugfs_evl_show`, `DEFINE_SHOW_ATTRIBUTE(debugfs_evl)`.
- Public helpers: `idxd_device_init_debugfs`, `idxd_device_remove_debugfs`, `idxd_init_debugfs`, `idxd_remove_debugfs`.
- Uses `struct idxd_device` and `struct idxd_evl` from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Control flow
- Module/global setup starts with `idxd_init_debugfs()`, which creates `debugfs/<KBUILD_MODNAME>` if debugfs is initialized.
- Per-device setup `idxd_device_init_debugfs()` creates `debugfs/<root>/<device-name>` and, when EVL exists, an `event_log` file backed by `debugfs_evl_show`.
- `debugfs_evl_show()` locks the EVL, reads `EVLSTATUS`, prints head/tail state, then walks the circular event log from tail+1 around the ring, switching the `processed` flag once it reaches the hardware head. Each valid entry is formatted by `dump_event_entry()`, including decoded metadata, completion-record content, and raw qwords.
- Teardown uses `debugfs_remove_recursive()` both per-device and globally.

## Dependencies
- Linux debugfs and seq_file APIs.
- MMIO access to EVL registers from the IDXD core.
- EVL allocation/setup from [device.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/device.c) and lifecycle coordination from [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c).

## Integration points
- `idxd_init_module()` in [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c) initializes the global root.
- `idxd_pci_probe_alloc()` in [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c) calls `idxd_device_init_debugfs()` after device registration.
- EVL content depends on the device-side setup done in [device.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/device.c).

## Risks
- Debugfs output traverses raw event-log memory and assumes entry layout matches the selected device type; corrupted EVL contents can generate confusing output.
- The “processed” heuristic is inferred from current head/tail positions and may be hard to interpret during concurrent fault handling.
- This is debug-only visibility; lack of debugfs does not imply missing EVL functionality.

## Test/build signals
- Global debugfs setup success is reported indirectly by non-error return from `idxd_init_debugfs()`.
- Presence of `debugfs/<module>/<device>/event_log` is the runtime validation signal for EVL support.
