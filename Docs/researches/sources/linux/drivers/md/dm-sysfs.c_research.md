# Research: sources/linux/drivers/md/dm-sysfs.c

## Purpose
`dm-sysfs.c` creates the per-mapped-device `dm` sysfs kobject and exposes mapped-device attributes such as name, UUID, suspension state, blk-mq compatibility, and the deprecated request-based merge-deadline attribute.

## Important APIs/Data Structures
- `struct dm_sysfs_attr` wraps a sysfs `struct attribute` with mapped-device-aware show/store callbacks.
- `DM_ATTR_RO()` and `DM_ATTR_RW()` build typed attribute objects.
- Attributes are `name`, `uuid`, `suspended`, `use_blk_mq`, and `rq_based_seq_io_merge_deadline`.
- `dm_sysfs_ops` routes sysfs reads/writes through mapped-device lookup and reference management.
- `dm_ktype` binds sysfs ops, default attribute groups, and `dm_kobject_release()`.

## Control Flow
Sysfs reads call `dm_attr_show()`, which recovers the `dm_sysfs_attr`, checks for a show handler, obtains the mapped device from the kobject with `dm_get_from_kobject()`, calls the attribute-specific show function, and drops the reference. Writes follow the same pattern through `dm_attr_store()`.

The name and UUID attributes call `dm_copy_name_and_uuid()` and append newlines. `suspended` emits `dm_suspended_md(md)`. `use_blk_mq` always emits true for userspace compatibility. The merge-deadline read/write handlers are implemented in `dm-rq.c`.

`dm_sysfs_init()` initializes and adds the mapped device's DM kobject under the disk device kobject. `dm_sysfs_exit()` drops the kobject reference and waits for the release completion.

## Dependencies
This file depends on sysfs and dm-ioctl headers, `dm-core.h` for mapped-device kobject/name/UUID/reference helpers, and `dm-rq.h` for the deprecated request-based attribute.

## Integration Points
- Called by mapped-device creation/destruction code to attach and detach sysfs state.
- The attribute group becomes visible under the block disk's `dm` kobject.
- Request-based compatibility sysfs behavior is delegated to `dm-rq.c`.

## Risks
- Attribute handlers must hold a mapped-device reference while accessing `md`; missing `dm_put()` would leak references.
- `dm_sysfs_exit()` must wait for kobject release completion to avoid freeing mapped-device state while sysfs still references it.
- `strcat()` after `dm_copy_name_and_uuid()` assumes the copied strings fit in the sysfs buffer.
- `use_blk_mq` is compatibility-only and no longer represents a selectable mode.

## Test/Build Signals
- Build validates attribute handler prototypes against sysfs ops and `dm-rq.h`.
- Runtime tests should read name, UUID, suspended, use_blk_mq, and merge-deadline attributes.
- Device removal tests should verify no sysfs use-after-free and that `dm_sysfs_exit()` completes.
