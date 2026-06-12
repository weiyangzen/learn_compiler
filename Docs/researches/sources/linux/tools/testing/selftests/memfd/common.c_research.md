# Research: sources/linux/tools/testing/selftests/memfd/common.c

## Purpose
This file implements shared memfd selftest helpers for huge-page sizing and memfd creation. It centralizes the switch between normal memfd and hugetlb-backed memfd testing.

## Important APIs/Data Structures
The global `int hugetlbfs_test` controls whether `sys_memfd_create()` ORs `MFD_HUGETLB` into caller-provided flags. `default_huge_page_size()` parses `/proc/meminfo` for `Hugepagesize:` and returns bytes.

## Control Flow
`default_huge_page_size()` opens `/proc/meminfo`, reads line by line with `getline()`, scans for the huge page size in kB, shifts to bytes, frees the line buffer, and closes the file. `sys_memfd_create()` conditionally augments flags and calls `syscall(__NR_memfd_create, name, flags)`.

## Dependencies
It depends on `/proc/meminfo`, `<linux/memfd.h>`, syscall numbers, and standard stdio/unistd APIs.

## Integration Points
`memfd_test.c` and `fuse_test.c` link this file. The hugetlbfs wrapper sets test mode through the shared global before running the same logic against huge pages.

## Risks
The parser expects the conventional `Hugepagesize:` meminfo format. The global mode is process-wide and must be set before memfd creation. Adding `MFD_HUGETLB` transparently changes semantics of all helper-created memfds.

## Test/Build Signals
Build success confirms shared declarations match `common.h`. Runtime failure to determine huge page size causes hugetlbfs tests to abort or skip through callers.
