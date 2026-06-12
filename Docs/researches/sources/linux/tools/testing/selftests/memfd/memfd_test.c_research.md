# Research: sources/linux/tools/testing/selftests/memfd/memfd_test.c

## Purpose
This is the main memfd selftest suite. It validates `memfd_create()` argument handling, sealing semantics, exec/noexec and `vm.memfd_noexec` policy, resizing/write restrictions, sharing across dup/open/fork/mmap, and both normal and hugetlb-backed memfds.

## Important APIs/Data Structures
The file defines many assertion helpers around `sys_memfd_create()`, `fcntl(F_GET_SEALS/F_ADD_SEALS)`, `ftruncate()`, `fallocate()`, `mmap()`, `mprotect()`, `fchmod()`, `/proc/self/fd`, and `/proc/sys/vm/memfd_noexec`. Important seal constants include `F_SEAL_SHRINK`, `F_SEAL_GROW`, `F_SEAL_WRITE`, `F_SEAL_FUTURE_WRITE`, `F_SEAL_EXEC`, and `F_SEAL_SEAL`.

## Control Flow
`main()` optionally enables hugetlbfs mode, then runs creation tests, basic sealing, exec/noexec cases, write/future-write/shrink/grow/resize sealing, sysctl namespace tests if PID namespaces exist, sharing tests via dup/mmap/open/fork, and repeats sharing tests while a clone thread shares file table/fs/vm state. Helpers abort immediately on unexpected results.

## Dependencies
It depends on memfd and sealing UAPI, hugetlb support for optional mode, PID namespaces for sysctl nesting coverage, SysV semaphores for nested wait coordination, `/proc` sysctls, and common helpers.

## Integration Points
The binary is built as `TEST_GEN_PROGS` and is invoked directly and by `run_hugetlbfs_test.sh`. It is the broad regression test for memfd ABI behavior used by other memory-management paths.

## Risks
The test modifies `/proc/sys/vm/memfd_noexec` inside PID namespaces and requires namespace support for full coverage. It aborts rather than emitting granular kselftest subresults. Some paths are skipped for hugetlbfs because writes are unsupported.

## Test/Build Signals
Pass prints section banners and ends with `memfd: DONE`. Abort output names the failed helper and expected operation. Hugetlb mode changes the banner to `memfd-hugetlb:` and requires enough huge pages.
