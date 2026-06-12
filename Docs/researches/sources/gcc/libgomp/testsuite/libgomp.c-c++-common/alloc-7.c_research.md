# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-7.c

## Purpose
Exercises `omp_calloc` semantics across default, custom, and fallback-linked allocators. In addition to alignment, it verifies that returned storage is zero-initialized before the test mutates it.

## Important APIs / Data Structures
The file uses `omp_calloc`, `omp_free`, `omp_set_default_allocator`, `omp_get_default_allocator`, `omp_init_allocator`, and `omp_destroy_allocator`. Trait arrays specify alignment, fallback mode, pool size, and allocator chaining through `omp_atk_fb_data`.

## Control Flow
`main` allocates zeroed buffers from several allocator configurations, checks alignment and element-wise zero state, writes sentinels into the ranges, and verifies expected failure when pool or fallback policy forbids another allocation. Later blocks switch the default allocator and exercise the same behaviors through `omp_null_allocator` and the C++ overload form.

## Dependencies
It depends on `<omp.h>`, `<stdint.h>`, and `<stdlib.h>`, plus runtime support for the OpenMP allocator API family. No auxiliary project-local helpers are needed.

## Integration Points
This test is the calloc analogue of `alloc-1.c` and pairs with `alloc-8.c`, which adds explicit alignment arguments. It targets allocator runtime correctness rather than directive parsing or lowering.

## Risks
A runtime can pass alignment but fail zero-initialization, or vice versa, so both dimensions matter here. The fallback-chain sections are also sensitive to allocator ownership because freeing with `omp_null_allocator` must still resolve to the allocator that served the request.

## Test / Build Signals
The loops that insist every element starts at zero are the strongest behavioral signal. The file is a standard run test with no extra DejaGNU options.
