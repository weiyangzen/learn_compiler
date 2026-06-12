# Research: sources/linux/tools/testing/selftests/mm/vm_util.h

## Purpose
`vm_util.h` declares shared mm selftest helpers and constants for pagemap bits, kpageflags bits, page sizing, forced page reads, procmap queries, userfaultfd registration, THP/hugetlb checks, KSM, sysfs, mremap, and hwpoison utilities.

## Important APIs/Data Structures
- Defines pagemap bit masks such as `PM_SOFT_DIRTY`, `PM_UFFD_WP`, `PM_SWAP`, and `PM_PRESENT`.
- Defines kpageflags masks such as `KPF_COMPOUND_HEAD`, `KPF_HWPOISON`, and `KPF_THP`.
- `struct procmap_fd` combines a maps fd and `struct procmap_query`.
- Inline `psize()` and `pshift()` cache process page size and shift.
- Inline `force_read_pages()`, `skip_test_dodgy_fs()`, `log_test_start()`, `log_test_result()`, and `sz2ord()` support common test idioms.

## Control Flow
- Header inline helpers lazily initialize global page-size state and provide small utility loops.
- The declared functions are implemented mostly in `vm_util.c` and are invoked by mm tests as needed.

## Dependencies
- Includes libc and Linux fs headers, `kselftest.h`, and expects kernel headers with `struct procmap_query`.
- `FORCE_READ` relies on volatile access to prevent compiler optimization.

## Integration Points
- Included by userfaultfd common code and multiple mm selftests.
- Bridges mm tests to procfs, sysfs, pagemap, userfaultfd, and kernel-specific page-state observations.

## Risks
- Header-level globals require exactly one linked definition from `vm_util.c`.
- Some macros mirror kernel ABI bits; stale definitions can misreport kernel state if ABI changes.
- Inline logging stores the test name in a static buffer, so concurrent use would not be thread-safe.

## Test/Build Signals
- Compile success requires compatible kernel UAPI headers.
- Failures in the helper declarations usually cascade into mm selftest build failures.
