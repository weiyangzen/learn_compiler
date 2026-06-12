# Research: sources/linux/tools/testing/selftests/sparc64/drivers/adi-test.c

## Purpose
This sparc64 selftest exercises the privileged ADI driver exposed at `/dev/adi` by reading, writing, preading, pwriting, and seeking ADI version tags for physical memory ranges.

## Important APIs/data structures
- Defines ADI constants `ADI_BLKSZ`, `ADI_MAX_VERSION`, and `MAX_RANGES_SUPPORTED`.
- Tracks `/proc/iomem` System RAM ranges in `start_addr`, `end_addr`, and `range_count`.
- Uses `struct stats` with per-syscall instances for read, pread, write, pwrite, and seek timing.
- Helper functions include `build_memory_map`, `read_adi`, `pread_adi`, `write_adi`, `pwrite_adi`, `seek_adi`, and eight test functions.

## Control flow
`main` builds a memory map from `/proc/iomem`, opens `/dev/adi`, then iterates the `tests` function array. Tests write random ADI version bytes to aligned and unaligned offsets using positional and sequential I/O, read them back, compare expected values, and exercise unusual lseek behavior. At the end, syscall timing statistics are printed when debug output is enabled and kselftest exits pass or fail based on accumulated failures.

## Dependencies
The test depends on sparc64, the ADI kernel driver and `/dev/adi`, access to `/proc/iomem`, the `rd %tick` instruction for timing/randomization, and the kselftest framework.

## Integration points
`drivers_test.sh` loads or probes the `adi` module before running this binary. The drivers Makefile builds it as the generated test file.

## Risks
- Physical memory ranges are parsed from `/proc/iomem` with a fixed maximum of five ranges.
- The test writes ADI version tags near selected RAM addresses, so it is tightly coupled to driver semantics and hardware support.
- The checked-in source contains duplicated declarations in this snapshot around `pwrite_adi` and `test6_rw_aligned_9434bytes`, which is a build-risk signal for this source copy.

## Test/build signals
Build signal is successful compilation of `adi-test`; duplicate declarations would surface as compiler errors if present in the active source. Runtime signal is one pass/fail line for each of the eight ADI tests, followed by `ksft_exit_pass` only if no failures were recorded.
