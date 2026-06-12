# Research: sources/gcc/libgomp/testsuite/libgomp.c/allocate-6.c

## Purpose
Tests lower-level `allocate` clause semantics around variables that should or should not be dynamically allocated after OpenMP lowering.

## Important APIs/Data Structures
Important OpenMP allocator types include `omp_allocator_handle_t`, `omp_alloctrait_t`, and named memory spaces or allocator constants consumed by the runtime. Principal OpenMP constructs are allocate(no_alloc) allocator(omp_default_mem_alloc); allocate(no_alloc2, is_alloc2); allocate(iii, jjj, kkk, ptr); parallel default(none) firstprivate(iii, jjj, kkk, ptr) if(0); parallel default(firstprivate) if(0); allocate(iii, jjj, kkk, ptr); ... . Notable dependencies visible at the source level are omp.h.

## Control Flow
The file is driven by check_int, check_ptr, no_alloc_func, no_alloc2_func, omp_parallel, omp_target, main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Source-level includes: omp.h. Harness directives request: do run; additional-options "-fdump-tree-omplower".

## Integration Points
These tests sit at the boundary between libgomp runtime allocation APIs, environment-variable parsing, and offload/device memory semantics. Regressions here often indicate allocator-trait parsing bugs or mismatches between host and device memory models.

## Risks
Allocator tests are exposed to platform capability differences, plugin support, and runtime diagnostics formatting. Small message or fallback-policy changes can break them even when memory still works.

## Test/Build Signals
Harness/build directives: do run; additional-options "-fdump-tree-omplower". Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
