# Research: sources/linux/drivers/md/dm-zoned.h

## Purpose

`dm-zoned.h` is the shared internal interface for the `dm-zoned` target. It defines the fixed 4 KiB block geometry, device and zone descriptors, zone flags, logging helpers, and cross-file function prototypes used by target I/O, metadata management, and reclaim.

## Important APIs/Data Structures

- Block geometry macros define the target's permanent 4 KiB block size and conversions between blocks and 512-byte sectors: `dmz_blk2sect()`, `dmz_sect2blk()`, `dmz_bio_block()`, and `dmz_bio_blocks()`.
- `struct dmz_dev` describes each backing device: `bdev`, metadata/reclaim pointers, UUID, capacity, device index, zone counts and offsets, flags, zone size, and mapped/unmapped random/sequential lists.
- `struct dm_zone` describes one logical zone: list link, device pointer, flags, activation refcount, ID, write pointer in blocks, valid-block weight, mapped chunk, and optional buffer-zone relationship.
- Zone flag bits distinguish cache, random, sequential, offline, read-only, metadata, data, buffer, reserved, reclaim, sequential-write error, and reclaim-terminate states.
- Accessor macros such as `dmz_is_seq()`, `dmz_is_buf()`, `dmz_weight()`, and `dmz_seq_write_err()` keep callers readable.
- Public prototypes are grouped by implementation file: metadata, reclaim, and target health checking.
- Inline helpers `dmz_activate_zone()`, `dmz_deactivate_zone()`, and `dmz_is_active()` manage zone refcounts and feed reclaim access accounting.

## Control Flow

This header does not execute standalone control flow, but it defines the contracts that control flow depends on. The target calculates chunks and chunk-relative blocks from bio sectors. Metadata owns all `struct dm_zone` instances and exposes lookup/allocation/validity operations. Reclaim uses the same zone flags and mapping APIs to select and move zones. Zone activation prevents reclaim from moving zones while I/O is active, and deactivation records recent activity before decrementing the refcount.

## Dependencies

The header includes kernel block, Device Mapper, kcopyd, list, spinlock, mutex, workqueue, rwsem, rbtree, radix-tree, and shrinker headers. It declares opaque `struct dmz_metadata` and `struct dmz_reclaim` so the three implementation files can share pointers without exposing private layouts.

## Integration Points

`dm-zoned-target.c`, `dm-zoned-metadata.c`, and `dm-zoned-reclaim.c` all include this header. It is the only shared contract for metadata construction/destruction, chunk mapping, validity bitmaps, reclaim lifecycle, and backing-device health checks. It also defines the logging macros that prepend the backing device or metadata label to DM log messages.

## Risks

Because the header encodes the target's persistent geometry assumptions, changing `DMZ_BLOCK_SHIFT` or conversion macros would affect metadata format and all I/O alignment logic. Zone flag values are shared across files; reordering or reinterpreting them can silently break state transitions. The `DMZ_BDEV_DYING`, `DMZ_CHECK_BDEV`, and `DMZ_BDEV_REGULAR` macros use bit values rather than bit indexes, so callers must treat them as mask values. Inline deactivation assumes `zone->dev->reclaim` is valid.

## Test/Build Signals

Build failures in any `dm-zoned` source file often point back to this header because it carries the shared prototypes. Behavioral tests should verify 4 KiB alignment enforcement, chunk calculation at zone boundaries, correct active-zone refcounts during concurrent I/O and reclaim, and consistent status counters for random/cache/sequential mapped and unmapped zones.
