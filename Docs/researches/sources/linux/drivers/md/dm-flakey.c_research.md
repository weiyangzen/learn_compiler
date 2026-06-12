# Research: sources/linux/drivers/md/dm-flakey.c

## Purpose

`dm-flakey.c` implements the Device Mapper `flakey` test target. It alternates between up and down intervals and, during down intervals, can fail reads, drop or error writes, corrupt selected bytes, or randomly corrupt reads/writes to test upper-layer resilience.

## Important APIs/Data Structures

- `struct flakey_c` is the target context. It stores backing device, start time, start sector, up/down intervals, feature flags, fixed corruption parameters, random corruption probabilities, and bio flag masks.
- `enum feature_flag_bits` defines `ERROR_READS`, `DROP_WRITES`, and `ERROR_WRITES`.
- `struct per_bio_data` stores whether a bio can be corrupted and the original iterator needed to corrupt read data in `end_io`.
- `parse_features()` parses and validates optional behavior.
- Target hooks are in `flakey_target`: constructor/destructor, map, end_io, status, ioctl preparation, zoned report, and device iteration.

## Control Flow

- `flakey_ctr()` parses `<dev_path> <offset> <up interval> <down interval> [<#feature args> [<arg>]*]`, validates interval arithmetic, parses feature options, opens the backing device, and enables per-bio data.
- If no explicit behavior is supplied, `parse_features()` defaults to erroring both reads and writes during down intervals.
- `flakey_map()` computes elapsed seconds since table load. During up intervals, bios are simply remapped. During down intervals, reads may be killed immediately or later corrupted in `flakey_end_io()`, writes may be dropped, errored, cloned and corrupted, or remapped.
- Fixed write corruption clones the bio into private pages, mutates the clone, and submits it directly so the caller's original pages are not modified.
- Read corruption happens in `flakey_end_io()` after a successful lower-device read, using the saved iterator from map time.
- Random corruption compares a random remainder against a probability in `PROBABILITY_BASE`.
- Zone management operations bypass flakey failure/corruption logic and are remapped normally.

## Dependencies

- Device Mapper target APIs, dm argument parsing, per-bio data, status emission, and target offset handling.
- Linux bio iteration/cloning/allocation, page mapping, random number generation, bit flags, zoned block support, and block-device ioctl/reporting helpers.

## Integration Points

- Users configure behavior through dm table feature arguments such as `error_reads`, `drop_writes`, `error_writes`, `corrupt_bio_byte`, `random_read_corrupt`, and `random_write_corrupt`.
- `STATUSTYPE_TABLE` reconstructs all feature arguments for table status.
- `prepare_ioctl()` forwards ioctls only when the mapping covers the whole backing device with zero offset.
- Zoned-device integration exposes `report_zones` and intentionally passes zone management operations through.

## Risks

- Feature combinations are intentionally constrained. Drop/error writes conflict with write corruption, and error reads conflict with read corruption.
- Corruption byte indexes are one-based in table arguments and converted to zero-based internally; boundary coverage matters.
- Cloning large writes may partially accept bios to `UIO_MAXIOV << PAGE_SHIFT`; this changes bio size expectations for callers.
- Down/up interval logic uses `jiffies` converted to seconds, so behavior changes only at one-second granularity.
- Corrupting reads in `end_io` depends on `per_bio_data` being initialized for data bios during a down interval.

## Test/Build Signals

- Build signals include `module_dm(flakey)` and optional zoned report-zone compilation.
- Table tests should cover default failure behavior, duplicate/conflicting feature flags, invalid probabilities, corrupt byte parsing, interval overflow, and zero total interval rejection.
- Runtime tests should verify up/down cycling, dropped write completion, errored write status, read kill, fixed read/write corruption, random corruption probability bounds, and zone-management pass-through.
