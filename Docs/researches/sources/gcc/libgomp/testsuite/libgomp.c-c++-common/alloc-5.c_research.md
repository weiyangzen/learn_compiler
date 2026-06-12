# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-5.c

## Purpose
Exercises `omp_aligned_alloc` across default allocators, custom allocators, fallback chains, and default-allocator indirection. It is the alignment-focused counterpart to `alloc-1.c`.

## Important APIs / Data Structures
The file uses `omp_aligned_alloc`, `omp_free`, `omp_set_default_allocator`, `omp_get_default_allocator`, `omp_init_allocator`, and `omp_destroy_allocator`. It relies on `omp_alloctrait_t` arrays to request specific alignment, pool size, and fallback behavior.

## Control Flow
`main` validates default-memory aligned allocations first, then creates a 64-byte aligned custom allocator and checks successful and failed allocations according to pool policy. Later sections create fallback-linked allocators, verify that alignment tracks the active allocator rather than the call-site alignment alone, and repeat the checks through the C++ convenience overload path.

## Dependencies
It depends on `<omp.h>`, `<stdint.h>`, and `<stdlib.h>`, together with runtime support for OpenMP allocator APIs. No project-local helpers are used.

## Integration Points
This test complements `alloc-1.c`, `alloc-7.c`, and `alloc-8.c` by focusing on one allocation primitive at a time. It primarily exercises allocator runtime code paths rather than OpenMP directive lowering.

## Risks
Alignment bugs are the obvious risk, but fallback handling is equally important because the test expects different effective alignments depending on which allocator in the chain serves the request. Incorrect default-allocator dispatch through `omp_null_allocator` would also surface here.

## Test / Build Signals
The repeated modulus checks against 32, 64, and 128-byte boundaries are the main runtime signal. The file is a standard run test with explicit aborts and no special harness flags.
