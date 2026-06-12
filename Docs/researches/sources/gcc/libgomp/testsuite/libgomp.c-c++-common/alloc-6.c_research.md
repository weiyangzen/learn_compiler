# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-6.c

## Purpose
Tests overflow and oversized-request handling for the OpenMP allocator API family. It ensures the runtime returns `NULL` instead of wrapping sizes or creating invalid allocations.

## Important APIs / Data Structures
The test uses `omp_init_allocator`, `omp_alloc`, `omp_aligned_alloc`, `omp_calloc`, `omp_aligned_calloc`, `omp_free`, and `omp_destroy_allocator`. Its main data inputs are a trait array configuring alignment and default-memory fallback plus the computed `large_sz` values near `size_t` limits.

## Control Flow
`main` creates one allocator, performs an initial successful aligned allocation, and then issues increasingly large requests through each allocation entry point, expecting `NULL` every time. It also derives a second near-overflow size by shifting and incrementing `~(size_t)0` to test multiplication overflow in the calloc variants.

## Dependencies
Dependencies are limited to `<omp.h>`, `<stdint.h>`, and `<stdlib.h>`, plus a runtime implementation of the allocator APIs. No harness-side environment variables or helper headers are needed.

## Integration Points
This file covers error handling that complements the success-path allocator tests in the same directory. It is useful for validating shared size-check code across `omp_alloc`, aligned alloc, and calloc-family entry points.

## Risks
These cases are easy to mishandle if the runtime delegates too directly to underlying allocators without checked arithmetic. Because the test only inspects `NULL` vs non-`NULL`, it would not catch subtler issues such as partial truncation if an allocator still returned a valid pointer.

## Test / Build Signals
The two `large_sz` constructions are the key signal that the test is probing overflow boundaries instead of ordinary allocation failure. It is a plain run test with immediate `abort()` assertions.
