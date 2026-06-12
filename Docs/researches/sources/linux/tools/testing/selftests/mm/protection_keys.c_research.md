# Research: sources/linux/tools/testing/selftests/mm/protection_keys.c

## Purpose
This is the main functional test for userspace memory protection keys. It verifies pkey allocation/freeing, pkey assignment to VMAs, access and write faults, kernel-mediated accesses, ptrace behavior, execute-only mappings, initialization state, huge-page mappings, and unsupported-CPU behavior.

## Important APIs/data structures
Global state tracks the current iteration, test number, `shadow_pkey_reg`, pkey fault counts, and last `si_pkey`. Helpers include `hw_pkey_get()`, `hw_pkey_set()`, `pkey_disable_set()`, `pkey_disable_clear()`, `alloc_pkey()`, `alloc_random_pkey()`, `mprotect_pkey()`, and allocator variants in `pkey_malloc[]`. `struct pkey_malloc_record` records mappings for cleanup.

## Control flow
`main()` installs signal handlers, checks support, handles unsupported CPUs with a negative syscall test, initializes shadow state, optionally prepares hugetlb pages, then runs `run_tests_once()` for 22 iterations. Each iteration allocates a random key, creates memory through rotating allocator backends, runs one function from `pkey_tests[]`, frees the mapping and key, and checks expected pkey fault accounting.

## Dependencies
The file depends on `pkey-helpers.h`, `pkey_util.c`, architecture pkey headers, ptrace, futex, vmsplice, signal handling, hugepage sysfs, `/etc/passwd` for kernel write tests, and optional ftrace control when enabled. x86 and arm64 compile extra ptrace pkey-register tests.

## Integration points
`run_vmtests.sh` runs `protection_keys_32` and/or `protection_keys_64` under the `pkey` category when built. The program stresses kernel pkey syscalls, VMA pkey propagation, signal `SEGV_PKUERR` reporting, XSAVE/POE ptrace register sets, and access checks in direct userspace and kernel GUP/copy paths.

## Risks
This test intentionally manipulates process permission registers and expects signal handlers to repair state, so shadow-register mismatches can abort quickly. Several paths are architecture-specific or privilege-sensitive. Hugetlb setup writes `/proc/sys/vm/nr_hugepages`; ftrace support, if enabled at compile time, writes tracing sysfs files. Random key allocation and allocator rotation broaden coverage but can make failures less localized.

## Test/build signals
Build success requires the correct architecture pkey header and syscall constants. Runtime success prints each test as passed for every iteration and ends with `done (all tests OK)`. Unsupported systems should run only the negative unsupported syscall check. Failures usually appear as `pkey_assert()` exits, unexpected/missing `SEGV_PKUERR`, ptrace register mismatch, or pkey allocation exhaustion count errors.
