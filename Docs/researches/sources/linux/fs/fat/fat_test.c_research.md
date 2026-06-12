# Research: sources/linux/fs/fat/fat_test.c

## Purpose
`fat_test.c` contains KUnit tests for core FAT helper behavior, primarily short-name checksums and FAT timestamp conversion/truncation.

## Important APIs/Data Structures
- `fat_checksum_test()` validates the 8.3 alias checksum helper.
- `struct fat_timestamp_testcase`, `struct fat_unix2fat_clamp_testcase`, and `struct fat_truncate_atime_testcase` define parameterized timestamp cases.
- `fat_test_set_time_offset()` initializes a minimal `msdos_sb_info` with `tz_set` and `time_offset`.
- Tests call `fat_time_fat2unix()`, `fat_time_unix2fat()`, and `fat_truncate_atime()`.
- `fat_test_suite` registers the `fat_test` KUnit suite.

## Control Flow
The suite builds arrays of test cases, wraps them with `KUNIT_ARRAY_PARAM`, and runs conversion tests in both directions. Cases cover the supported FAT date range, leap-year boundaries, timezone offsets, odd-second VFAT centisecond handling, clamping below 1980 and above 2107, optional null centisecond output, and atime truncation to local midnight.

## Dependencies
The file includes KUnit and `fat.h`. It relies on exported symbols from `misc.c` and the inline checksum helper from `fat.h`. It constructs fake superblock-private state without mounting a filesystem.

## Integration Points
These tests verify helper behavior used by `dir.c`, `namei_msdos.c`, `namei_vfat.c`, `inode.c`, and `file.c` when serializing or interpreting directory-entry timestamps and long-name checksums.

## Risks
The tests focus on pure helpers and do not cover directory mutation, FAT chain allocation, NLS conversion, writeback, or mount parsing. Timezone sign conventions are subtle: `time_offset` is minutes from UTC as used by mount options and converted internally by `fat_tz_offset()`.

## Test/Build Signals
The primary signal is KUnit registration via `kunit_test_suites(&fat_test_suite)`. A successful run confirms checksum constants, boundary timestamp conversion, clamping, no-centisecond mode, and atime day truncation. Build requires FAT test configuration plus exported helper visibility.
