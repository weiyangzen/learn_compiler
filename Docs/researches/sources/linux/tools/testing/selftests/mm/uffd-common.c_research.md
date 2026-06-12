# Research: sources/linux/tools/testing/selftests/mm/uffd-common.c

## Purpose
`uffd-common.c` is the shared implementation layer for the userfaultfd selftests. It allocates anonymous, shmem, and hugetlb test regions, opens and negotiates userfaultfd, registers ranges, handles page-fault events, and provides helpers for UFFDIO_COPY, UFFDIO_MOVE, UFFDIO_CONTINUE, write-protect, wake, and cleanup.

## Important APIs/Data Structures
- Exports the global operation tables `anon_uffd_test_ops`, `shmem_uffd_test_ops`, and `hugetlb_uffd_test_ops`.
- Uses `uffd_global_test_opts_t` for shared memory ranges, page counts, pipe fds, userfaultfd state, aliases, and feature flags.
- Uses `struct uffd_args` for per-thread fault counters and optional custom fault handler callbacks.
- Provides `area_mutex()` and `area_count()` to locate per-page mutex and counter metadata inside test pages.
- Wraps `memfd_create`, `mmap`, `madvise`, `ioctl(UFFDIO_*)`, `/dev/userfaultfd`, and the `userfaultfd` syscall path.

## Control Flow
- Allocation is dispatched through `uffd_test_ops`: anonymous maps private anonymous memory; shmem and hugetlb create memfds, map source/destination ranges, and optionally create aliases.
- `uffd_test_ctx_init()` runs optional testcase hooks, allocates source and destination ranges, opens userfaultfd, initializes per-page counters, releases destination pages, and creates per-thread stop pipes.
- `uffd_poll_thread()` polls userfaultfd plus a stop pipe, dispatching page faults, fork, remove, and remap events.
- `uffd_handle_page_fault()` distinguishes write-protect, minor, and missing faults. Write-protect faults clear WP, minor faults modify the backing alias then continue, and missing faults copy source pages into destination.
- Cleanup closes pipes and userfaultfd and unmaps all tracked ranges.

## Dependencies
- Includes `uffd-common.h`, which brings in Linux userfaultfd headers, pthreads, kselftest, and `vm_util.h`.
- Depends on `vm_util.c` helpers such as `read_pmd_pagesize()`, `check_huge_shmem()`, `uffd_register()`, and `uffd_unregister()`.
- Depends on kernel support for `memfd_create`, hugetlb memfd flags, userfaultfd ioctls, `madvise()` modes, and `poll()`.

## Integration Points
- Used directly by `uffd-stress.c`, `uffd-unit-tests.c`, and `uffd-wp-mremap.c`.
- The operation tables are selected by callers based on memory type, so this file is the memory-backend abstraction boundary for userfaultfd tests.
- The default fault handler is replaceable through `struct uffd_args`, letting unit tests inject poison or move-specific behavior.
- The alias mapping callbacks let shmem and shared hugetlb tests direct retry ioctls at alternate mappings.

## Risks
- Many paths call `err()` and exit immediately, so failures abort the whole process rather than returning recoverable status.
- Shared mappings, aliases, and remap event handling mutate global test options and must stay synchronized with callers.
- The missing-fault path relies on glibc pthread mutex access behavior to reject unexpected write faults.
- Resource cleanup assumes page counts and page sizes still match all mapped regions.

## Test/Build Signals
- Builds as a support object for userfaultfd mm selftests.
- Runtime success is observed through callers' kselftest pass/fail output and userfault statistics.
- Skip/fail behavior depends on userfaultfd privileges, kernel features, hugetlb availability, and `/dev/userfaultfd` or syscall support.
