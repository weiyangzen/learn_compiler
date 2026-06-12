# Research: sources/gcc/libgomp/testsuite/libgomp.c/alloc-managed-4.c

## Purpose
Negative test for freeing managed memory after the default device is reset to host; it expects the libgomp diagnostic and failure path.

## Important APIs/Data Structures
Important OpenMP allocator types include `omp_allocator_handle_t`, `omp_alloctrait_t`, and named memory spaces or allocator constants consumed by the runtime. This file relies more on runtime/library calls or harness directives than on explicit `#pragma omp` syntax in the body. Notable dependencies visible at the source level are omp.h, stdint.h.

## Control Flow
The file is driven by main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Source-level includes: omp.h, stdint.h. Harness directives request: do run; require-effective-target omp_managedmem; shouldfail ""; output "libgomp: attempted to free managed memory at 0x\[0-9a-f\]+, but the default device is set to the host device". Managed-memory coverage depends on an offload target that advertises `omp_managedmem`; some AMDGCN runs additionally require XNACK-enabled offload options.

## Integration Points
These tests sit at the boundary between libgomp runtime allocation APIs, environment-variable parsing, and offload/device memory semantics. Regressions here often indicate allocator-trait parsing bugs or mismatches between host and device memory models.

## Risks
Allocator tests are exposed to platform capability differences, plugin support, and runtime diagnostics formatting. Small message or fallback-policy changes can break them even when memory still works.

## Test/Build Signals
Harness/build directives: do run; require-effective-target omp_managedmem; shouldfail ""; output "libgomp: attempted to free managed memory at 0x\[0-9a-f\]+, but the default device is set to the host device". Expected stdout/stderr includes regexes such as `libgomp: attempted to free managed memory at 0x\[0-9a-f\]+, but the default device is set to the host device`. This is an expected-failure-style runtime test: success means the documented diagnostic appears and execution follows the failing path. Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
