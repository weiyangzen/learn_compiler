# Research: sources/linux/fs/btrfs/volumes.h

## Purpose
`volumes.h` is the public Btrfs volume, device, chunk, RAID profile, and logical-to-physical mapping contract. It defines the data structures used to represent devices and filesystem-wide device sets, the mapping records used by I/O submission, and the prototypes for scanning, opening, resizing, balancing, chunk allocation, device statistics, and chunk-map lookup.

## Important APIs/Data Structures
- Constants such as `BTRFS_MAX_DATA_CHUNK_SIZE`, `BTRFS_MAX_DISCARD_CHUNK_SIZE`, `BTRFS_STRIPE_LEN`, `BTRFS_RAID1_MAX_MIRRORS`, and the superblock write-error sentinel describe global volume limits.
- `enum btrfs_raid_types`, `enum btrfs_chunk_allocation_policy`, `enum btrfs_read_policy`, and `enum btrfs_map_op` describe chunk profile indexes, allocation policy, mirrored-read policy, and read/write mapping intent.
- `struct btrfs_device` holds per-device state: list links, owning `btrfs_fs_devices`, opened block device, zoned info, state bits, device id, size/accounting counters, flush bio/completion, scrub context, device statistics, allocation extent tree, sysfs kobject, and temporary per-profile accounting.
- `struct btrfs_fs_devices` groups all devices for an FSID/metadata UUID pair and tracks open/missing/total devices, allocation-capable devices, seed devices, mount holding/open counts, sysfs objects, chunk allocation/read policies, and per-profile available-space estimates.
- `struct btrfs_io_context` is the mapped I/O context returned by mapping code. It tracks refs, map type, original bio, mirror/error state, device-replace duplicate stripes, RAID stripe tree ordering, full-stripe logical address, and a flexible array of `btrfs_io_stripe` entries.
- `struct btrfs_chunk_map` records a logical chunk range, chunk type, stripe geometry, refcount, verification state, and stripe array.
- Helper macros/functions provide atomic or seqcount-protected 64-bit device size access, chunk-map allocation sizing, stripe-number-to-offset conversion, bio-op-to-map-op conversion, device stat updates, device name rendering, fs-device holding counters, and per-profile availability lookup.
- Exported prototypes cover device scanning/open/close/removal, new device initialization, grow/shrink, balance and relocation, chunk creation/removal, chunk-map lookup, logical mapping, discard mapping, repair mapping, superblock reading, device stats, degradability checks, swapfile pin checks, and zoned repair.

## Control Flow
Mount and scan paths discover devices into `btrfs_fs_devices`, then open them and populate each `btrfs_device`. Chunk-tree reading creates `btrfs_chunk_map` records that map logical ranges to device stripes.

I/O paths call `btrfs_map_block()` or related repair/discard mapping helpers with a logical address and operation. The mapping layer returns either a simple `btrfs_io_stripe` or a refcounted `btrfs_io_context`, which the submit path later releases with `btrfs_put_bioc()`.

Space-management paths allocate chunks with `btrfs_create_chunk()` and persist them through `btrfs_chunk_alloc_add_chunk_item()`. Device resize, removal, balance, relocation, and chunk removal flows use the same structs to update device extents, chunk maps, and device accounting.

Statistics flow through the inline atomic helpers. Writers update individual `dev_stat_values` and then increment `dev_stats_ccnt` with barriers; readers and transaction writers can detect stat changes by checking the counter.

## Dependencies
The header depends on Linux block-device, bio, atomic, list, mutex, kobject, refcount, completion, rbtree, sort, and log2 APIs, plus UAPI Btrfs formats. It includes local Btrfs headers for messages, extent I/O trees, and filesystem definitions. It forward-declares transaction, block-group, zoned-device, and space-info types used by the public prototypes.

## Integration Points
- `zoned.h` and zoned implementation code use `struct btrfs_device`, `struct btrfs_fs_devices`, `struct btrfs_io_context`, `struct btrfs_io_stripe`, and `BTRFS_STRIPE_LEN` geometry.
- I/O submission uses `btrfs_map_block()`, `btrfs_map_repair_block()`, `btrfs_map_discard()`, `btrfs_get_bioc()`, and `btrfs_put_bioc()` to translate logical addresses into block-device bios.
- Mount, sysfs, ioctl, balance, device replace, scrub, and chunk allocation code share `btrfs_fs_devices` and `btrfs_device` state.
- RAID profile indexing is tied to on-disk `BTRFS_BLOCK_GROUP_*` bits through compile-time assertions, so profile tables and mapping logic rely on the enum values staying stable.
- Per-profile availability and read-policy fields connect device accounting to allocation decisions and mirrored read routing.

## Risks
- The RAID index conversion depends on compile-time assumptions about profile bit ordering; changing on-disk profile bits would break table indexing.
- 64-bit device size fields need the generated getters/setters on 32-bit SMP or preemptible builds to avoid torn reads.
- `btrfs_io_context` has a flexible stripe array and refcounted lifetime; callers must not free or mutate it after handing it to mapped I/O users.
- Device state bits encode mount, missing-device, replace-target, flush, readahead, and device-item state; stale bits can misroute I/O or corrupt device accounting.
- Chunk maps must be removed from the rb-tree before `btrfs_free_chunk_map()` can release them, enforced by an assertion.
- Device-stat memory ordering relies on the barrier pairing documented in the inline helpers.

## Test/Build Signals
- Build coverage should catch enum/static-assert drift, prototype mismatches with the volume implementation, and missing dependencies for inline helpers.
- Runtime signals include successful multi-device mount/open/close, degraded mount checks, chunk tree loading, logical-to-physical mapping for each supported profile, device replace duplicate stripes, balance relocation, grow/shrink, and stat reporting/reset.
- Zoned builds should exercise `chunk_alloc_policy`, `btrfs_repair_one_zone()`, and `btrfs_chunk_map_device_clear_bits()` users.
- Sanity-test builds expose chunk-map allocation/add helpers and `alloc_btrfs_io_context()` for focused mapping tests.
