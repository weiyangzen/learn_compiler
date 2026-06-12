# Research: sources/gcc/libgomp/testsuite/libgomp.c/allocator-5.c

## Purpose
Negative parser test for an invalid trait value in `OMP_ALLOCATOR`; the runtime should reject it and fall back cleanly.

## Important APIs/Data Structures
Important OpenMP allocator types include `omp_allocator_handle_t`, `omp_alloctrait_t`, and named memory spaces or allocator constants consumed by the runtime. This file relies more on runtime/library calls or harness directives than on explicit `#pragma omp` syntax in the body. Notable dependencies visible at the source level are omp.h.

## Control Flow
The file is driven by main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Source-level includes: omp.h. Harness directives request: set-target-env-var OMP_ALLOCATOR "omp_const_mem_space:access=none,pinned=false"; output ".*libgomp: Invalid value for environment variable OMP_ALLOCATOR when parsing: none,pinned=false.*".

## Integration Points
These tests sit at the boundary between libgomp runtime allocation APIs, environment-variable parsing, and offload/device memory semantics. Regressions here often indicate allocator-trait parsing bugs or mismatches between host and device memory models.

## Risks
Allocator tests are exposed to platform capability differences, plugin support, and runtime diagnostics formatting. Small message or fallback-policy changes can break them even when memory still works.

## Test/Build Signals
Harness/build directives: set-target-env-var OMP_ALLOCATOR "omp_const_mem_space:access=none,pinned=false"; output ".*libgomp: Invalid value for environment variable OMP_ALLOCATOR when parsing: none,pinned=false.*". Expected stdout/stderr includes regexes such as `.*libgomp: Invalid value for environment variable OMP_ALLOCATOR when parsing: none,pinned=false.*`. Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
