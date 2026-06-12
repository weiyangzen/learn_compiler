# Research: sources/linux/include/linux/mtd/ubi.h

## Purpose
This header exposes the in-kernel UBI volume consumer API. It lets other kernel code inspect UBI devices and volumes, open volumes by number/name/path, read/write/erase/map logical eraseblocks, and subscribe to UBI volume lifecycle notifications.

## Important APIs/Data Structures
- `UBI_ALL`, `UBI_MAX_SG_COUNT`, and open mode constants `UBI_READONLY`, `UBI_READWRITE`, `UBI_EXCLUSIVE`, `UBI_METAONLY` define caller-facing limits and access modes.
- `struct ubi_volume_info` describes a volume, including IDs, size, static-volume integrity state, alignment, usable LEB size, name, and character device identity.
- `struct ubi_device_info` describes the containing UBI device: LEB sizing, LEB start offset, I/O granularity, read-only mode, and character device number.
- `struct ubi_sgl` wraps up to 64 scatterlist entries with `list_pos` and `page_pos` cursors for repeated scatter-gather reads.
- `struct ubi_notification` packages device and volume info for notifier callbacks.
- Public operations include `ubi_open_volume*()`, `ubi_close_volume()`, `ubi_leb_read*()`, `ubi_leb_write()`, `ubi_leb_change()`, `ubi_leb_erase()`, `ubi_leb_unmap()`, `ubi_leb_map()`, `ubi_is_mapped()`, and `ubi_sync()`.

## Control Flow
Consumers usually call `ubi_get_device_info()` or open a volume, then use the returned opaque `struct ubi_volume_desc *` for LEB operations. `ubi_read()` and `ubi_read_sg()` are inline convenience wrappers that call the checked read variants with `check = 0`. Notification flow is inverted: clients register a `notifier_block`, then receive `UBI_VOLUME_*` events with a populated `struct ubi_notification`.

## Dependencies
The header depends on `linux/ioctl.h`, `linux/types.h`, `linux/scatterlist.h`, and the UAPI UBI definitions from `mtd/ubi-user.h`. It also uses kernel device types such as `dev_t`, `struct device`, and `struct notifier_block`.

## Integration Points
This is the bridge between UBI core internals and kernel subsystems that store data on UBI volumes, such as flash filesystems or platform code. Its notification API integrates with the generic kernel notifier mechanism, and the SG path integrates with the scatterlist I/O model.

## Risks
LEB offsets, lengths, and volume open modes are caller-controlled, so misuse can corrupt flash or violate exclusivity. `ubi_sgl_init()` only resets cursors; callers must still initialize the underlying `scatterlist` entries. Static-volume fields such as `corrupted` and `upd_marker` have distinct meanings, and confusing them can lead to using damaged data.

## Test/Build Signals
Build coverage comes from users that include this header with UBI enabled. Useful behavioral signals are successful volume open/close paths, LEB read/write/erase tests, interrupted volume update handling, scatter-gather reads across multiple calls, and notifier registration/unregistration.
