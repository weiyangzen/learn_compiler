# Research: sources/linux/block/holder.c

## Purpose
This file maintains the deprecated block-holder sysfs relationship between a holding disk and a claimed slave block device. Its main job is to create and remove reciprocal `slaves/` and `holders/` symlinks so stacked block devices remain visible in sysfs.

## Important APIs/Data Structures
- `struct bd_holder_disk` stores one holder relationship per `(disk, slave holder_dir)` pair, including a reference count and the held `holder_dir` kobject.
- `bd_link_disk_holder()` creates the relationship and exports it via sysfs links.
- `bd_unlink_disk_holder()` tears the relationship down and drops the held kobject reference.
- `bd_find_holder_disk()` searches `disk->slave_bdevs` for an existing relation.
- `blk_holder_mutex` serializes list and link updates.

## Control Flow
- `bd_link_disk_holder()` first rejects invalid self-links and missing `slave_dir`, then pins the slave device's `bd_holder_dir` while the underlying disk is still live.
- Under `blk_holder_mutex`, it either bumps the existing `refcnt` or allocates a new `bd_holder_disk`, creates `disk->slave_dir -> bdev` and `bdev->holders -> disk` symlinks, and records the relation on `disk->slave_bdevs`.
- On partial failure it unwinds the created link and drops the extra kobject reference.
- `bd_unlink_disk_holder()` finds the relation, decrements the refcount, and when it reaches zero removes both symlinks, releases the pinned kobject, and deletes the list node.

## Dependencies
- Uses `struct block_device`, `struct gendisk`, `sysfs_create_link()`, and kobject lifetime primitives from the block core and driver model.
- Assumes `disk->slave_dir` and `bdev->bd_holder_dir` were created by `genhd.c` and `partitions/core.c`.

## Integration Points
- Intended for stacked drivers such as device-mapper style holders that already use this legacy interface.
- Visibility lands in `/sys/block/<holder>/slaves/*` and `/sys/block/<slave>/holders/*`, which some userspace tooling may inspect.

## Risks
- Lifetime handling is subtle because teardown can race with disk removal; the explicit extra kobject reference is what keeps cleanup safe past `del_gendisk()`.
- The API assumes the caller has already claimed the slave device, so misuse can publish misleading holder topology.

## Test/Build Signals
- Build signals are straightforward: this file is small and depends on `disk->slave_bdevs` support being enabled in the surrounding block structures.
- Runtime verification is mostly sysfs-focused: link creation, duplicate link refcounting, teardown on last unlink, and behavior during disk removal.
