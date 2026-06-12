# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-12.c

## Purpose
Tests `omp_aligned_calloc` across built-in and custom memory spaces, including high-bandwidth and large-capacity allocators. It specifically checks zero-initialization in addition to alignment and allocator-fallback semantics.

## Important APIs / Data Structures
The file uses `omp_aligned_calloc`, `omp_free`, `omp_set_default_allocator`, `omp_get_default_allocator`, `omp_init_allocator`, and `omp_destroy_allocator`. It adds helper `check_all_zero` plus trait arrays that cover alignment, pool size, fallback, and memory partition hints.

## Control Flow
`main` allocates from several allocators, invokes `check_all_zero` on each returned block, then verifies expected alignment and element-wise zero state before mutating the buffers. It repeats the pattern for custom allocators and fallback chains, including default-allocator routing through `omp_null_allocator`, and aborts if any call that should fail returns non-NULL.

## Dependencies
Dependencies are `<omp.h>`, `<stdint.h>`, and `<stdlib.h>`, together with runtime support for OpenMP allocator APIs and possibly NUMA/memkind-backed memory spaces. No project-local helpers are required.

## Integration Points
This file pairs naturally with `alloc-8.c`, which tests `omp_aligned_calloc` in the default memory space without the extra memory-space commentary, and with `alloc-11.c`, which uses the same backend assumptions for realloc. It exercises allocator runtime logic rather than directive lowering.

## Risks
Zero-initialization and alignment are both observable here, so a runtime could pass one dimension and fail the other. As with `alloc-11.c`, optional backend behavior around alternate memory spaces can make failures host-dependent.

## Test / Build Signals
The top comment documents optional NUMA/memkind integration and the decision not to verify partition placement strictly. The test is otherwise a direct run test with explicit `abort()` checks and no extra harness directives.
