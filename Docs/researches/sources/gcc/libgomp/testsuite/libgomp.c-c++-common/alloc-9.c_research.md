# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-9.c

## Purpose
Provides the baseline `omp_realloc` test for default and custom allocators in the default memory space. It checks size growth and shrinkage, data preservation, allocator changes, and default-allocator dispatch.

## Important APIs / Data Structures
The file uses `omp_alloc`, `omp_realloc`, `omp_free`, `omp_set_default_allocator`, `omp_get_default_allocator`, `omp_init_allocator`, and `omp_destroy_allocator`. It builds several `omp_alloctrait_t` arrays to control alignment, fallback, pool size, and chained allocators via `omp_atk_fb_data`.

## Control Flow
`main` first reallocates default-memory buffers through expansion, contraction, and zero-size deallocation, then repeats the pattern for a custom aligned allocator. It later exercises allocator migration between two custom allocators, verifies expected failures where pool policy forbids a resize, and finishes by routing realloc through the installed default allocator with `omp_null_allocator`.

## Dependencies
It depends on `<omp.h>`, `<stdint.h>`, and `<stdlib.h>`, plus runtime support for OpenMP allocator APIs. No project-local helpers or environment directives are needed.

## Integration Points
This file is the default-memory precursor to `alloc-11.c`, which adds alternate memory spaces and partition hints. It is also a natural companion to `alloc-1.c`, showing the same allocator configurations through `omp_realloc` instead of `omp_alloc`.

## Risks
`omp_realloc` is more complex than plain allocation because it couples data preservation, possible pointer movement, allocator routing, and zero-size semantics. Bugs in cross-allocator migration or fallback resolution can show up here even when simpler allocation tests pass.

## Test / Build Signals
The repeated sentinel-value checks before and after resizing are the strongest runtime signal. The file is a plain run test with no extra DejaGNU options.
