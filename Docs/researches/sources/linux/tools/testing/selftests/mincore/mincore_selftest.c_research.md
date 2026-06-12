# Research: sources/linux/tools/testing/selftests/mincore/mincore_selftest.c

## Purpose
This kselftest validates `mincore()` API error handling and residency reporting for anonymous pages, huge pages, regular file mappings, and tmpfs mappings.

## Important APIs/Data Structures
It uses `mincore()`, `mmap()`, `mlock()`, `munlock()`, `madvise(MADV_DONTNEED)`, `MAP_HUGETLB`, `O_TMPFILE`, `fallocate()`, and kselftest harness `TEST()` cases. `FILE_SIZE` is 4 MB and vectors use one byte per page.

## Control Flow
`basic_interface` checks documented invalid inputs and errno values. Anonymous and huge-page tests verify pages are initially non-resident, become resident after touch/lock, and anonymous pages become non-resident after unlock plus `MADV_DONTNEED`. File-backed tests map an allocated temporary file, verify no initial residency, touch the middle, and check the touched page plus possible readahead. The tmpfs test repeats the file-backed pattern without readahead assumptions.

## Dependencies
It depends on mincore support, mmap/fallocate, tmpfs at `/dev/shm`, optional hugetlb pages, and a filesystem supporting `O_TMPFILE` for the regular file test.

## Integration Points
This binary is the sole mincore selftest target. It exercises user-visible VM residency semantics across memory types used by other mm tests.

## Risks
Readahead behavior is environment-dependent; the test only checks broad expectations. Huge-page coverage skips when pages or config are unavailable. Filesystem support for `O_TMPFILE`/`fallocate` can skip or fail specific cases.

## Test/Build Signals
Harness pass means expected residency bits and errno values matched. Skips are expected for missing huge pages or unsupported temporary-file features.
