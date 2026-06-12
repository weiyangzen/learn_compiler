# Research: sources/linux/tools/testing/selftests/mm/uffd-stress.c

## Purpose
`uffd-stress.c` stress-tests userfaultfd by repeatedly bouncing memory between source and destination mappings while concurrent threads fault, copy, verify, and write-protect pages.

## Important APIs/Data Structures
- Uses `uffd_global_test_opts_t`, `struct uffd_args`, and the memory backend operations from `uffd-common`.
- Defines bounce mode bits for random access, racing faults, verification, and poll versus blocking read handling.
- Uses `pthread` workers, `getrandom()`, `fcntl()` nonblocking toggles, `uffd_register()`, `UFFDIO_COPY`, `UFFDIO_WRITEPROTECT`, and per-page mutex/counter helpers.

## Control Flow
- `main()` parses `<test type> <MiB> <bounces>`, selects anon/shmem/hugetlb backend, probes features, sizes the test by online CPUs, and checks hugepage availability.
- `userfaultfd_stress()` initializes the common context, then loops over bounces.
- Each bounce registers destination ranges, drops destination pages, resets per-thread stats, runs `stress()`, clears write protection, unregisters ranges, optionally verifies counters, swaps source and destination mappings, and reports faults.
- `stress()` creates per-CPU locking, userfault handler, and background copy threads. Background threads copy pages while locking threads generate faults and verify counters.
- A SIGALRM handler periodically enables EEXIST retry testing for UFFDIO_COPY.

## Dependencies
- Depends on `uffd-common.c/h` and `vm_util.c` for all userfaultfd and hugepage helpers.
- Requires `__NR_userfaultfd`; otherwise the fallback `main()` skips.
- Runtime depends on userfaultfd feature bits, available hugepages for hugetlb mode, pthreads, and kselftest skip codes.

## Integration Points
- Command-line test types map directly to `anon_uffd_test_ops`, `shmem_uffd_test_ops`, or `hugetlb_uffd_test_ops`.
- Shares the common fault handler but alternates between `uffd_poll_thread()` and a local blocking `uffd_read_thread()`.
- Expected to be built and invoked as part of mm kselftests, with shell or harness selection outside this file.

## Risks
- The test is intentionally racy and timing-sensitive; false failures can occur on resource-starved systems.
- Hugetlb mode depends on free hugepage accounting and may skip or fail if reservations change concurrently.
- Signal-driven toggling of retry behavior modifies global state and assumes a single active stress context.
- The test caps worker count at 32 to avoid zero page slices, but very small memory sizes still trigger usage failure.

## Test/Build Signals
- Prints page counts, bounce mode, and `userfaults:` statistics per bounce.
- Returns `KSFT_SKIP` for missing hugepages or missing syscall definition; otherwise returns the stress result.
- A pass is no detected memory corruption and all bounces completed.
