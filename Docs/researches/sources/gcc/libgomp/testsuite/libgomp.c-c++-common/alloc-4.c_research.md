# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/alloc-4.c

## Purpose
Confirms that zero-sized allocation requests consistently return `NULL` across the OpenMP allocation API family. It also checks that a custom allocator configured with abort fallback still treats zero-sized requests as non-allocating.

## Important APIs / Data Structures
The test covers `omp_alloc`, `omp_aligned_alloc`, `omp_calloc`, `omp_aligned_calloc`, `omp_init_allocator`, and `omp_destroy_allocator`. Its trait array requests a tiny pool and `omp_atv_abort_fb` fallback to make non-zero over-allocation behavior irrelevant.

## Control Flow
`main` first issues zero-sized requests through the built-in null/default allocator paths and aborts if any return non-NULL. It then optionally creates a custom allocator and repeats the same zero-sized calls, again requiring `NULL` without triggering allocator-fallback behavior.

## Dependencies
The file depends on `<omp.h>` and `<stdlib.h>`, plus runtime support for the allocator API family. No helper code or environment variables are used.

## Integration Points
This is a boundary-condition companion to the richer allocator tests. It probes argument normalization and early-return paths that must stay consistent across all allocation entry points.

## Risks
Zero-size behavior is easy for runtimes to accidentally inherit from libc allocation semantics, which often allow non-NULL pointers. The custom allocator branch also means feature availability differences can affect whether the second half of the test runs.

## Test / Build Signals
There are no extra DejaGNU directives; the signal comes from the uniform expectation that every zero-sized call returns `NULL`. The file is a plain runtime check.
