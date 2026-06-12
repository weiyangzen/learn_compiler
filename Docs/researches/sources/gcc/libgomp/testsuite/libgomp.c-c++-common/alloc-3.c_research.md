# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-3.c

## Purpose
Verifies that the `OMP_ALLOCATOR` environment variable correctly seeds the runtime default allocator and that nested parallel regions observe the same value. It is an environment-propagation test for allocator defaults.

## Important APIs / Data Structures
The file uses `getenv`, `strcmp`, `omp_get_default_allocator`, and nested `#pragma omp parallel` regions. There are no custom data structures beyond the environment string pointer.

## Control Flow
`main` reads `OMP_ALLOCATOR`; if the environment is set to `omp_cgroup_mem_alloc`, it checks that the current thread, threads in an outer parallel region, and threads in a nested parallel region all report that allocator as their default. If the environment is absent or different, the test becomes a no-op and returns success.

## Dependencies
It depends on `<string.h>`, `<stdlib.h>`, and `<omp.h>`, and on the DejaGNU harness setting `OMP_ALLOCATOR` and `OMP_DISPLAY_ENV` as requested by the leading directives. Nested parallel support in the runtime is also implicitly required.

## Integration Points
This test connects the testsuite harness environment machinery from `Makefile.am` / `Makefile.in` with allocator state observed through the OpenMP runtime. It complements `alloc-2.c`, which mutates defaults programmatically instead of via environment variables.

## Risks
Because the test is conditional on the environment string, harness misconfiguration can silently turn it into a no-op. It also assumes the runtime exposes the environment-chosen allocator consistently through nested parallel regions, which touches both allocator state and team startup behavior.

## Test / Build Signals
The `dg-set-target-env-var` directives are the main signals here: the test explicitly depends on `OMP_ALLOCATOR` and `OMP_DISPLAY_ENV`. It is otherwise a simple run test with nested parallel checks.
