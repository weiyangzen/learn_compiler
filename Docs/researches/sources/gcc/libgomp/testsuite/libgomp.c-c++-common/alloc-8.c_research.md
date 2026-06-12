# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-8.c

## Purpose
Tests `omp_aligned_calloc` in the default memory space and through custom/fallback allocators. It combines the guarantees of `omp_calloc` and `omp_aligned_alloc`: zeroed storage plus caller-visible alignment.

## Important APIs / Data Structures
The file uses `omp_aligned_calloc`, `omp_free`, `omp_set_default_allocator`, `omp_get_default_allocator`, `omp_init_allocator`, and `omp_destroy_allocator`. Trait arrays cover alignment, pool sizing, default-memory fallback, and allocator fallback data.

## Control Flow
`main` allocates aligned zeroed buffers under several allocator configurations, checks both zero content and alignment, then mutates sentinel elements to prove the buffer is writable and correctly sized. It also verifies pool-exhaustion or fallback-disabled cases by requiring certain calls to return `NULL`, then repeats the default-allocator path through `omp_null_allocator`.

## Dependencies
Dependencies are `<omp.h>`, `<stdint.h>`, and `<stdlib.h>`, plus an OpenMP runtime with allocator support. No helper headers are involved.

## Integration Points
This file extends the semantics covered by `alloc-5.c` and `alloc-7.c` into the combined aligned-calloc entry point. It also serves as the simpler counterpart to `alloc-12.c`, which repeats similar checks for alternate memory spaces.

## Risks
The combined API surface makes it easy for a runtime to get one of the guarantees wrong, especially when fallback allocators change the effective alignment. It is also sensitive to the correct interpretation of the explicit alignment argument versus the allocator's own alignment trait.

## Test / Build Signals
The test is a straightforward run case with explicit `abort()` checks. Repeated validation of zero-filled ranges and 32/64/128-byte alignment are the dominant runtime signals.
