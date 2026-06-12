# Research: sources/linux/tools/testing/selftests/mm/vm_util.c

## Purpose
`vm_util.c` implements shared memory-management selftest helpers for pagemap, PAGEMAP_SCAN, smaps/status parsing, hugepage detection, userfaultfd registration, procmap queries, sysfs access, KSM controls, hwpoison cleanup, and low-level mremap wrappers.

## Important APIs/Data Structures
- Exports cached page-size globals `__page_size` and `__page_shift`.
- Provides pagemap helpers: `pagemap_get_entry()`, `pagemap_is_softdirty()`, `pagemap_is_swapped()`, `pagemap_is_populated()`, and `pagemap_get_pfn()`.
- Provides hugepage helpers: `read_pmd_pagesize()`, `check_huge_anon()`, `check_huge_file()`, `check_huge_shmem()`, `allocate_transhuge()`, `default_huge_page_size()`, and `detect_hugetlb_page_sizes()`.
- Provides userfaultfd registration wrappers and `struct procmap_fd` operations.
- Provides KSM and hwpoison helpers for sysfs/debugfs interactions.

## Control Flow
- Pagemap checks read `/proc/self/pagemap`; when `PAGEMAP_SCAN` is supported, they cross-check ioctl categories against pagemap bits.
- Smaps helpers find a VMA header and then scan within that block for metrics or VmFlags.
- Hugepage functions read sysfs or `/proc/meminfo`, scan `/sys/kernel/mm/hugepages`, and inspect pagemap/kpageflags.
- Procmap helpers open `/proc/$pid/maps`, configure `PROCMAP_QUERY`, and query VMAs by address.
- KSM helpers read and write KSM sysfs knobs and wait for scan progress where needed.

## Dependencies
- Uses Linux headers for userfaultfd, fs ioctls, PAGEMAP_SCAN, and PROCMAP_QUERY.
- Reads `/proc/self/pagemap`, `/proc/self/smaps`, `/proc/self/status`, `/proc/meminfo`, THP sysfs, hugetlb sysfs, KSM sysfs, and hwpoison debugfs.
- Depends on `kselftest.h` for fail-fast reporting.

## Integration Points
- Shared by many mm selftests, including the userfaultfd files in this work item.
- `vm_util.h` publishes the helper prototypes and inline page-size accessors.
- Userfaultfd helpers here are lower-level registration utilities used by `uffd-common.c`.

## Risks
- Many helpers exit the whole test on read or consistency failures, so callers must only use them when the prerequisite file or ioctl should exist.
- `/proc` and sysfs formats or permissions can affect test results.
- PAGEMAP_SCAN cross-checks can fail if kernel behavior changes without matching pagemap semantics.
- KSM and hwpoison helpers require privileged or configured kernel environments.

## Test/Build Signals
- This file is not a standalone test; build success is observed through all mm tests that link it.
- Runtime signals include kselftest fail messages from helpers and skip/fail decisions in callers.
