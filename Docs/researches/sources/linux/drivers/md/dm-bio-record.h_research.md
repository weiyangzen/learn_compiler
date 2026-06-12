# Research: sources/linux/drivers/md/dm-bio-record.h

## Purpose
`dm-bio-record.h` provides small inline helpers for recording and restoring mutable `struct bio` state. It is intended for DM targets, such as multipath, that may need to resubmit a bio after lower layers have modified it.

## Important APIs/data structures
The main data structure is `struct dm_bio_details`, which stores `bi_bdev`, `__bi_remaining`, `bi_flags`, `bi_iter`, `bi_end_io`, and, when block integrity is enabled, `bi_integrity`. The inline APIs are `dm_bio_record()` and `dm_bio_restore()`.

## Control flow
Before submitting a bio to lower layers, a caller can call `dm_bio_record()` to snapshot mutable fields. If the bio must be retried or resubmitted, `dm_bio_restore()` writes the saved fields back into the bio, including resetting the atomic remaining count and optional integrity payload pointer.

## Dependencies
The header depends on kernel bio definitions and block integrity support through `<linux/bio.h>` and `<linux/blk-integrity.h>`. The integrity field is conditional on `CONFIG_BLK_DEV_INTEGRITY`.

## Integration points
Device-mapper targets include this header when they need retry/resubmission behavior. It integrates with the block layer by preserving bio iteration position, target block device, completion callback, flags, remaining count, and integrity metadata.

## Risks
Only selected mutable fields are recorded. If future block-layer changes add other fields mutated during submission, retries may need this helper updated. Restoring `__bi_remaining` and integrity payloads must match the bio lifecycle exactly; using stale details after a bio has been repurposed would be unsafe. The helper does not clone bio data; it only snapshots pointers and scalar fields.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_BLK_DEV_INTEGRITY`. Runtime tests should cover a DM target retry path where a submitted bio is restored and resubmitted, verifying that sector iterator, block device, flags, end I/O callback, remaining count, and integrity payload behave as expected.
