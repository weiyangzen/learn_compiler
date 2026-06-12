# Research: sources/linux/fs/btrfs/bio.h

## Purpose
This header defines the high-level Btrfs bio wrapper and submission API. It is the contract between Btrfs read/write/checksum/repair callers and the implementation that maps logical filesystem I/O to block devices.

## Important APIs/Data Structures
- `BTRFS_BIO_INLINE_CSUM_SIZE` reserves inline checksum storage for small data-read bios.
- `btrfs_bio_end_io_t` is the completion callback type used after Btrfs mapping, checksumming, splitting, and repair handling are complete.
- `struct btrfs_bio` embeds a block-layer `struct bio` as its last member and prepends Btrfs state: inode, file offset, checksum/read-repair state, ordered-write state, metadata parent check state, work item, callback/private pointer, pending split I/O counter, mirror number, saved error status, and bit flags.
- The union in `struct btrfs_bio` separates data-read checksum state, data-write ordered extent/checksum/zone state, and metadata-read parentness checking.
- `btrfs_bio(struct bio *bio)` converts an embedded block-layer bio pointer back to the containing Btrfs wrapper.
- Public functions initialize and tear down biosets, initialize or allocate Btrfs bios, end Btrfs bios, submit normal bios, submit metadata scrub repair writes, and issue direct read-repair writes.
- `REQ_BTRFS_CGROUP_PUNT` aliases `REQ_FS_PRIVATE` to mark bios that should be submitted through `blkcg_punt_bio_submit`.

## Control Flow
Callers allocate or embed a `struct btrfs_bio`, initialize it with an inode, file offset, completion callback, and private pointer, then submit it with `btrfs_submit_bbio`. The implementation may split the embedded `bio`, clone it for mirrors, run checksum work, and complete only after `pending_ios` reaches zero.

Read callers rely on the header-defined data-read fields for saved iterators and checksums. Write callers rely on ordered extent, ordered sums, checksum work, original logical/physical addresses, and async completion state. Metadata read callers use `parent_check` instead of data checksum state.

Repair callers either use `btrfs_repair_io_failure` to synchronously write corrected data to a specific mirror or `btrfs_submit_repair_write` to submit a scrub/metadata repair bio to one selected mirror, optionally redirecting to a device-replace target.

## Dependencies
The header depends on Linux `bio`, workqueue, and basic type definitions, plus Btrfs tree-checker structures. It forward-declares `btrfs_fs_info` and `btrfs_inode`; other concrete types used inside `struct btrfs_bio` are expected to be available through included Btrfs headers in translation units that use the full structure.

## Integration Points
- Btrfs file, metadata, scrub, repair, RAID, zoned, checksum, and ordered-extent code share this wrapper when submitting I/O.
- The embedded-`bio` layout means allocation must use the bioset offset matching `offsetof(struct btrfs_bio, bio)`.
- Completion callbacks supplied by higher layers are invoked by `btrfs_bio_end_io` after lower-level split/mirror/repair processing has converged.
- `mirror_num`, `can_use_append`, `is_scrub`, `is_remap`, and `csum_search_commit_root` are policy knobs set by callers or the submission path and consumed by the implementation.

## Risks
- `struct bio bio` must remain the last member, as allocation depends on appending enough memory before the embedded bio.
- The union fields are mode-specific. Treating a metadata bio as a data bio, or a read bio as a write bio, can corrupt unrelated state.
- `inode` is mandatory for normal `btrfs_bio_init`; data checksum and repair paths assume it identifies the root and filesystem.
- `pending_ios` and `status` are shared across split bios and clones, so callers should not complete or free the original bio outside the Btrfs completion path.
- `REQ_BTRFS_CGROUP_PUNT` consumes a private request flag and must not conflict with other per-filesystem `REQ_FS_PRIVATE` users on the same bio.

## Test/Build Signals
- Compile-time signals include successful use of the embedded-bio conversion, structure layout with `offsetof`, and all prototypes matching `bio.c`.
- Runtime coverage should include allocation/init/end I/O, normal submit, split submit, mirrored submit, data read checksum state, data write ordered state, metadata parent checking, repair writes, scrub bios, remap bios, and zone append writes.
- Failure signals include non-OK `blk_status_t` in the embedded bio, saved first split error in `status`, mirror number reporting, and assertion failures for invalid inode or alignment assumptions.
