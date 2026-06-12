# Research: sources/linux/fs/ext4/inode-test.c

## Purpose

`inode-test.c` is a KUnit test file for ext4 inode timestamp decoding. It verifies that `ext4_decode_extra_time()` correctly reconstructs `struct timespec64` seconds and nanoseconds from the 32-bit inode timestamp field plus ext4's extra timestamp bits.

The test data is derived from the ext4 inode timestamp encoding table documented in `Documentation/filesystems/ext4/inodes.rst`. It focuses on boundary values across negative 32-bit timestamps, nonnegative 32-bit timestamps, extra epoch bits, and nanosecond payload bits.

## Important APIs and Data Structures

- `struct timestamp_expectation` defines each parameterized test case: human-readable name, expected `timespec64`, raw `extra_bits`, whether the low 32-bit seconds MSB is set, and whether to use the lower or upper boundary for that sign class.
- `test_data[]` enumerates sixteen timestamp cases spanning 1901 through 2446 boundary ranges plus nanosecond checks.
- `get_32bit_time()` constructs the lower 32-bit timestamp input using `LOWER_MSB_0`, `UPPER_MSB_0`, `LOWER_MSB_1`, and `UPPER_MSB_1`.
- `timestamp_expectation_to_desc()` provides KUnit parameter descriptions.
- `KUNIT_ARRAY_PARAM(ext4_inode, test_data, timestamp_expectation_to_desc)` creates the parameter generator used by the test case.
- `inode_test_xtimestamp_decoding()` calls `ext4_decode_extra_time(cpu_to_le32(...), cpu_to_le32(...))` and validates `tv_sec` and `tv_nsec`.
- `ext4_inode_test_cases` and `ext4_inode_test_suite` register the suite named `ext4_inode_test`.

## Control Flow

KUnit invokes `inode_test_xtimestamp_decoding()` once for each entry in `test_data[]`. The test retrieves the current parameter from `test->param_value`, calls `get_32bit_time()` to choose one of four signed 32-bit boundary values, converts both inputs to little endian, and calls `ext4_decode_extra_time()`.

The result is checked with two `KUNIT_EXPECT_EQ_MSG()` assertions: one for seconds and one for nanoseconds. The diagnostic message includes the case name, MSB state, lower/upper-bound selector, and extra bits, so a failure identifies both the expected epoch range and raw encoded control bits.

Suite registration is static: `kunit_test_suites(&ext4_inode_test_suite)` exposes the cases to KUnit when the object is built.

## Dependencies

The file includes KUnit (`<kunit/test.h>`), kernel/time types (`<linux/kernel.h>`, `<linux/time64.h>`), and ext4 definitions through `"ext4.h"`. Its main production dependency is `ext4_decode_extra_time()`, which is expected to be available from ext4 inode timestamp helpers/macros.

The test also depends on endian conversion helpers (`cpu_to_le32`) and KUnit parameterization macros. It does not touch disk state, journaling, block mapping, or ext4 mount options.

## Integration Points

- Provides focused test coverage for timestamp decode logic used by inode load paths in `inode.c`, especially `EXT4_INODE_GET_CTIME`, `EXT4_INODE_GET_ATIME`, `EXT4_INODE_GET_MTIME`, and extended inode creation time decoding.
- Helps guard against regressions around ext4's extra epoch bits as the filesystem supports timestamp ranges beyond the signed 32-bit Unix time window.
- The suite is integrated through KUnit rather than xfstests; it can run in-kernel or under a KUnit-compatible test harness.

## Risks

- The test covers decoding boundaries but not encoding symmetry; a bug in timestamp writeback could pass this file's checks.
- The `extra_bits` field is intentionally broad in one case (`0xFFFFFFFF`) to validate nanosecond extraction and masking, but malformed on-disk timestamp policy is not otherwise tested here.
- Expected values are hand-coded. If ext4's timestamp contract changes, this test will need synchronized updates with the documentation and production decode logic.
- The test validates only seconds and nanoseconds from `ext4_decode_extra_time()` and does not test inode load/write functions directly.

## Test and Build Signals

- Build signal: the file must compile with ext4 KUnit test configuration and resolve `ext4_decode_extra_time()`.
- Runtime signal: KUnit suite name is `ext4_inode_test`; all parameterized cases should pass with no expectation failures.
- Useful command patterns in a kernel tree would select the ext4 inode KUnit suite and inspect KUnit output for the case descriptions generated from `test_data[]`.
- Failure output should identify whether `tv_sec` or `tv_nsec` diverged and print the named boundary case.
