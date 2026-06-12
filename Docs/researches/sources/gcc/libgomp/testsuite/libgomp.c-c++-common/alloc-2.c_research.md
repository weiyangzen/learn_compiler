# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-2.c

## Purpose
Checks that `omp_set_default_allocator` is thread-local enough for parallel code to observe different default allocators concurrently. It focuses on allocator selection under `omp_null_allocator` rather than on raw alignment semantics alone.

## Important APIs / Data Structures
The test uses `omp_init_allocator`, `omp_set_default_allocator`, `omp_alloc`, `omp_free`, `omp_get_thread_num`, and `omp_destroy_allocator`. Its only custom data is a simple trait array requesting 64-byte alignment with `omp_atv_null_fb` fallback and a bounded pool.

## Control Flow
`main` creates one custom allocator, then enters a 4-thread parallel region. Each thread alternates its default allocator between the custom allocator and `omp_default_mem_alloc`, allocates once, synchronizes, flips the default, allocates again, and verifies that only the threads currently using the custom allocator receive a non-NULL result from the second allocation.

## Dependencies
It depends on `<omp.h>`, `<stdint.h>`, and `<stdlib.h>`, plus a runtime that implements OpenMP allocator APIs and parallel execution. No auxiliary headers are involved.

## Integration Points
This test complements the single-thread allocator tests by proving that default-allocator state interacts correctly with `parallel` regions, which in turn depends on `team.c` for worker setup. It is a runtime semantics test rather than a compile-only parser test.

## Risks
The scenario is sensitive to whether default-allocator state is maintained per thread or accidentally shared more broadly. It also assumes deterministic pool exhaustion for the custom allocator, so changes in allocation strategy could affect the expected `NULL` outcome.

## Test / Build Signals
The `#pragma omp parallel num_threads(4)` region is the key signal that this is testing allocator state under concurrent execution. The file is a plain run test with explicit aborts.
