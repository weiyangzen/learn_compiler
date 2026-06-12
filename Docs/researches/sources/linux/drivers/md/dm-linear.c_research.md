# Research: sources/linux/drivers/md/dm-linear.c

## Purpose
`dm-linear.c` implements the Device Mapper `linear` target. It maps a contiguous logical target range onto a single underlying block device at a fixed sector offset, with optional passthrough support for flush, discard, secure erase, write zeroes, integrity, crypto, zoned, DAX, and atomic write capabilities.

## Important APIs/Data Structures
The central private structure is `struct linear_c`, holding the target device (`struct dm_dev *dev`) and the physical start sector. `linear_ctr()` parses `<dev_path> <offset>`, allocates the context, obtains the backing device with `dm_get_device()`, and configures target bio counts and bypass behavior. `linear_map()` rewrites the bio device and sector, returning `DM_MAPIO_REMAPPED`. `linear_status()`, `linear_prepare_ioctl()`, `linear_iterate_devices()`, and DAX callbacks expose target metadata and capabilities. `linear_target` registers these callbacks under the name `linear`.

## Control Flow
Construction validates the argument count, parses the sector offset with `sscanf()`, opens the backing device, then stores `linear_c` in `ti->private`. Mapping uses `dm_target_offset()` to translate a target-sector bio into the backing-device sector. Destruction returns the device reference and frees the context. Zone reporting and DAX operations reuse the same sector translation helper before forwarding to lower-layer APIs.

## Dependencies
This file depends on Device Mapper target registration, `dm_get_device()`/`dm_put_device()`, block bio helpers, zoned block helpers under `CONFIG_BLK_DEV_ZONED`, and DAX helpers under `CONFIG_FS_DAX`. It includes `dm.h` for local DM helpers and Linux block, bio, DAX, module, and device-mapper headers.

## Integration Points
`dm_linear_init()` and `dm_linear_exit()` are called by the larger DM module initialization path to register and unregister the target. The target integrates with DM table parsing, status emission, ioctl forwarding, device iteration, zone reporting, and direct-access paths. `linear_map()` is non-static, making it available to other local DM code that wants the same simple remapping behavior.

## Risks
The offset parse rejects overflow by checking `tmp != (sector_t)tmp`, but all later correctness depends on DM table validation ensuring the mapped range fits the backing device. Ioctls are forwarded only for whole-device mappings, which avoids unsafe partial-device passthrough. DAX pgoff translation assumes the backing device has a valid `dax_dev` when DAX callbacks are active.

## Test/Build Signals
Build coverage requires `CONFIG_DM` and optionally `CONFIG_BLK_DEV_ZONED` or `CONFIG_FS_DAX` to exercise conditional callbacks. Runtime signals include successful `linear` target registration, correct `dmsetup table/status` output, correct bio sector remapping, blocked ioctl forwarding for offset/partial mappings, and zone/DAX tests when those kernel options are enabled.
