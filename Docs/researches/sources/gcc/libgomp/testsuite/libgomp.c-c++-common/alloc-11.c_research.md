# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-11.c

## Purpose
Validates `omp_realloc` behavior across specialized memory spaces such as `omp_high_bw_mem_alloc` and `omp_large_cap_mem_alloc`, including environments where libgomp delegates to NUMA or memkind backends. It extends the baseline realloc checks to partition-hint-aware allocators and alternate memory spaces.

## Important APIs / Data Structures
The test uses `omp_alloc`, `omp_realloc`, `omp_free`, `omp_set_default_allocator`, `omp_get_default_allocator`, `omp_init_allocator`, and `omp_destroy_allocator`. Trait arrays exercise alignment, fallback modes, `omp_atk_partition` values (`nearest`, `interleaved`), pool sizing, and allocator fallback via `omp_atk_fb_data`.

## Control Flow
`main` first performs realloc growth/shrink/free-to-zero checks on built-in high-bandwidth and large-capacity allocators, then repeats the pattern for custom allocators created with partition hints. Later sections verify fallback between two allocators, transitions between source and destination allocators in `omp_realloc`, and default-allocator dispatch through `omp_null_allocator`, aborting on any alignment, preservation, or expected-failure mismatch.

## Dependencies
It depends on `<omp.h>`, `<stdint.h>`, and `<stdlib.h>`, plus runtime support for OpenMP 5 memory spaces and any optional NUMA or memkind integration mentioned in the leading comment. No project-local helper headers are used.

## Integration Points
This is the most feature-rich realloc test in the subset and probes runtime code paths that differ from the simpler default-memory realloc case in `alloc-9.c`. It complements `alloc-12.c`, which performs a similar extension for aligned calloc behavior.

## Risks
Backend variability is the main risk: systems without usable NUMA/memkind features may behave differently, and partition hints are explicitly documented as hard to verify deterministically. Because the test mixes allocator migration with alignment guarantees, regressions can show up as either data-loss bugs or layout/alignment mismatches.

## Test / Build Signals
The leading block comment is a strong build signal that behavior may depend on optional host libraries. The file is still a run test and uses direct `abort()` checks rather than DejaGNU scans.
