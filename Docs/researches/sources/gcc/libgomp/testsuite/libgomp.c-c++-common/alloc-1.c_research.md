# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-1.c

## Purpose
Exercises core `omp_alloc` / `omp_free` semantics for default allocators, user-created allocators, allocator fallback chains, and default-allocator indirection. It is the baseline allocation test for the OpenMP memory-allocation API in this subset.

## Important APIs / Data Structures
The test uses `omp_alloc`, `omp_free`, `omp_set_default_allocator`, `omp_get_default_allocator`, `omp_init_allocator`, and `omp_destroy_allocator`. Its main data inputs are trait arrays built from `omp_alloctrait_t`, covering alignment, pool size, fallback policy, and allocator-to-allocator fallback via `omp_atk_fb_data`.

## Control Flow
`main` first validates direct allocations from `omp_default_mem_alloc`, then creates a 64-byte aligned custom allocator with a 4096-byte pool and checks both success and expected failure when the pool is exhausted. It then builds allocator chains where one allocator falls back to another, checks alignment and implicit default-allocator resolution, and finally repeats the same semantics through the C++ overload style guarded by `#ifdef __cplusplus`.

## Dependencies
The file depends on `<omp.h>`, `<stdint.h>`, and `<stdlib.h>`, plus a runtime implementing OpenMP 5 allocator APIs. It does not require auxiliary project headers.

## Integration Points
This test hits allocator runtime paths rather than compiler lowering of clauses. It complements the broader allocator family in this work item (`alloc-5` through `alloc-12`) by focusing on plain `omp_alloc` behavior before aligned, calloc, or realloc variants.

## Risks
Allocator availability and behavior can vary by target, especially around pool exhaustion and fallback semantics. The test is also sensitive to correct default-allocator state restoration, because it intentionally routes `omp_null_allocator` through whatever default allocator was installed earlier.

## Test / Build Signals
There are no extra `dg-*` directives, so the file is a straightforward run test under the libgomp harness. The repeated alignment checks and expected-NULL branches are strong runtime signals for allocator trait handling.
