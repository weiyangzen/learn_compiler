# Research: sources/linux/tools/testing/selftests/mm/uffd-common.h

## Purpose
`uffd-common.h` defines the shared userfaultfd selftest API, state objects, operation tables, constants, and error helpers consumed by the userfaultfd stress, unit, and mremap tests.

## Important APIs/Data Structures
- `UFFD_FLAGS` standardizes `O_CLOEXEC | O_NONBLOCK | UFFD_USER_MODE_ONLY`.
- `struct uffd_global_test_opts` stores memory ranges, aliases, page sizing, fd state, per-page verification data, pipes, test type, and feature toggles.
- `struct uffd_args` stores per-worker counters and an optional page-fault callback.
- `struct uffd_test_ops` abstracts allocation, release, alias mapping, and PMD mapping checks for anon, shmem, and hugetlb memory.
- `struct uffd_test_case_ops` provides optional pre/post allocation hooks for individual tests.
- Declares wrappers for opening userfaultfd, registering/unregistering, reading messages, write-protecting ranges, copying/moving pages, and polling.

## Control Flow
- The header itself has no runtime flow, but it defines the contract: callers choose `uffd_test_ops`, populate `uffd_global_test_opts`, initialize context with `uffd_test_ctx_init()`, run test-specific fault activity, then call `uffd_test_ctx_clear()`.
- Fault handling flows through `uffd_poll_thread()` or direct reads and can use the default `uffd_handle_page_fault()` or a caller-provided handler.

## Dependencies
- Pulls in libc, pthread, Linux `userfaultfd.h`, `linux/mman.h`, kselftest, and `vm_util.h`.
- Requires `__SANE_USERSPACE_TYPES__` and `_GNU_SOURCE` for expected Linux userspace type and GNU API exposure.

## Integration Points
- Provides the shared ABI between `uffd-common.c` and all userfaultfd test drivers.
- Test type constants `TEST_ANON`, `TEST_HUGETLB`, and `TEST_SHMEM` coordinate command-line parsing and feature gating in callers.
- External globals `uffd_test_ops` and `uffd_test_case_ops` are intentionally mutable so each test can select a backend and hooks.

## Risks
- The global mutable operation pointers make ordering important: callers must set them before context initialization.
- Error macros exit the process, so helper users cannot recover from most failures.
- Struct layout and fields are tightly coupled to `uffd-common.c` and the specific tests in this directory.

## Test/Build Signals
- Build failures here surface across all userfaultfd selftests.
- Successful compile requires kernel headers exposing the userfaultfd structs and feature constants used by current tests.
