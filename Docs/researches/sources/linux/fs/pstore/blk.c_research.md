# Research: sources/linux/fs/pstore/blk.c

## Purpose
`blk.c` implements the pstore backend that stores records on block or block-like devices by registering a `pstore_zone_info` with the pstore/zone layer.

## Important APIs/Data Structures
Public APIs are `register_pstore_device()`, `unregister_pstore_device()`, and `pstore_blk_get_config()`. Important state includes module parameters for `kmsg_size`, `pmsg_size`, `console_size`, `ftrace_size`, `max_reason`, `best_effort`, and `blkdev`, plus `pstore_blk_lock`, `psblk_file`, and `pstore_device_info`. `struct pstore_device_info` carries the embedded zoned backend configuration.

## Control Flow
Dedicated non-block-device providers call `register_pstore_device()`, which validates callbacks and sizes, fills `dev->zone`, and calls `register_pstore_zone()`. In best-effort mode, late init allocates a generic device, opens the configured block device path, verifies it is a block device, derives total size, and registers it with generic `kernel_read()`/`kernel_write()` callbacks. Exit unregisters the zone, frees the best-effort device, and drops the opened file.

## Dependencies
The file depends on block-device APIs, `filp_open()`, kernel read/write helpers, early boot device lookup for built-in mode, module parameters, and the pstore/zone API.

## Integration Points
It feeds storage geometry and read/write callbacks to `zone.c`. The module parameter defaults come from pstore Kconfig. `pstore_blk_get_config()` exposes the effective configuration for other pstore/blk users.

## Risks
Best-effort writes lack a dedicated panic-safe `panic_write()` and intentionally fail in interrupt/IRQ-disabled contexts. Size alignment is critical because zone registration requires sector or 4 KiB alignment. The block device is opened with exclusive flags, so failures can reflect device availability rather than pstore logic.

## Test/Build Signals
Build signals include `CONFIG_PSTORE_BLK` selecting `CONFIG_PSTORE_ZONE` and resolving `register_pstore_zone()`. Runtime signals include successful attachment logs, rejected empty `blkdev` in best-effort mode, proper failure on non-block paths, and exported config values aligned to 4096-byte units.
