# Research: sources/linux/tools/testing/selftests/cachestat/test_cachestat.c

## Purpose
This selftest validates the `cachestat` syscall over ordinary files, tmpfs/shmem, and special device-like paths. It checks cached, dirty, writeback, evicted, and recently-evicted page accounting across controlled file operations.

## Important APIs/data structures
- Defines `NR_TESTS`, device-file candidates, and `enum file_type`.
- Uses `struct cachestat` and `struct cachestat_range`.
- Helpers include `print_cachestat`, `write_exactly`, `is_on_tmpfs`, `test_cachestat`, `run_cachestat_test`, and `main`.
- Uses syscalls and operations such as `open`, `write`, `fsync`, `mmap`, `posix_fadvise`, `syscall(__NR_cachestat, ...)`, and kselftest result macros.

## Control flow
`main` plans the test count and calls `run_cachestat_test` for supported file types. `test_cachestat` creates or opens a file, writes deterministic or random data, invokes cachestat over ranges, applies operations that should dirty, sync, or evict pages, and compares returned counters against expectations. Unsupported filesystem cases are skipped where appropriate.

## Dependencies
The test depends on kernel cachestat syscall support, page-cache behavior, tmpfs availability for shmem-style testing, writable temporary storage, and kernel headers defining the ABI.

## Integration points
It is built by the cachestat Makefile and runs as a kselftest for the cachestat syscall ABI and page-cache accounting behavior.

## Risks
- Page-cache state can be influenced by filesystem type, memory pressure, writeback timing, and readahead.
- Device-file tests depend on candidate paths existing and behaving as expected.
- Recent-eviction counters can be timing-sensitive.

## Test/build signals
Build signal is successful creation of `test_cachestat`. Runtime signal is a kselftest plan of nine tests with pass/skip/fail lines matching supported filesystem and syscall behavior.
