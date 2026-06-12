# Research: sources/linux/tools/testing/selftests/mm/uffd-unit-tests.c

## Purpose
`uffd-unit-tests.c` is the main userfaultfd functional test matrix. It validates userfaultfd API negotiation, registration ioctls, zeropage, move, write-protect, fork inheritance, minor faults, SIGBUS mode, event delivery, poison, and mmap-changing race behavior across anon, shmem, shmem-private, hugetlb, and hugetlb-private memory.

## Important APIs/Data Structures
- `mem_type_t` maps memory target names to backend ops and shared/private behavior.
- `uffd_test_case_t` defines each test name, function, target memory mask, required userfaultfd features, and optional allocation hooks.
- Uses pagemap bits such as `PM_UFFD_WP`, GUP debug ioctls from `gup_test.h`, and userfaultfd ioctls including API, COPY, ZEROPAGE, POISON, MOVE, CONTINUE, REGISTER, WRITEPROTECT.
- Uses `uffd_test_case_ops` hooks to request or prevent THP for move tests.

## Control Flow
- `main()` parses `-f`, `-l`, and `-h`, validates syscall and device userfaultfd API access, then iterates all test cases and memory types.
- For each eligible pair it initializes `uffd_global_test_opts`, probes required features, calls `uffd_test_ctx_init()`, runs the test function, and clears context.
- Individual tests create monitor threads, fork children, check pagemap state, inject faults, and validate expected counter or signal outcomes.
- List-only mode prints test names without initialization.

## Dependencies
- Depends on `uffd-common.c/h`, `vm_util.c/h`, `kselftest`, pthreads, pagemap, `madvise()`, `mremap()`, signals, and optional `/sys/kernel/debug/gup_test`.
- Requires `__NR_userfaultfd`; otherwise a skip-only fallback is built.
- Some cases require specific kernel feature bits such as `UFFD_FEATURE_MOVE`, `UFFD_FEATURE_POISON`, `UFFD_FEATURE_EVENT_FORK`, `UFFD_FEATURE_MINOR_SHMEM`, and `UFFD_FEATURE_WP_UNPOPULATED`.

## Integration Points
- Serves as the broad feature coverage consumer of `uffd-common`.
- Uses `vm_util` for pagemap reads, page size, and registration helpers.
- Produces kselftest counters through `ksft_inc_pass_cnt()`, `ksft_inc_fail_cnt()`, and `ksft_inc_xskip_cnt()`.

## Risks
- Kernel feature availability varies widely; skips are expected and meaningful.
- Some tests rely on debugfs `gup_test`, swap behavior, THP behavior, or `MADV_COLLAPSE`, making environment differences significant.
- Fork/event tests use busy waits on atomic flags and can expose synchronization fragility.
- The fallback skip path references `__file__`, which appears unusual and may depend on compiler handling.

## Test/Build Signals
- `-l` lists available tests; `-f TESTNAME` filters by substring.
- Final output reports pass, skip, fail, and total counts.
- Process exits `KSFT_FAIL` if any test failed, otherwise `KSFT_PASS`; missing userfaultfd support exits `KSFT_SKIP`.
