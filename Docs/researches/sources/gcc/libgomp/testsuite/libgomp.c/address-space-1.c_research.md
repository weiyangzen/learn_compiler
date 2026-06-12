# Research: sources/gcc/libgomp/testsuite/libgomp.c/address-space-1.c

## Purpose
Verifies that OpenMP target mapping interacts correctly with non-default address spaces, especially that alloc-mapped objects are device-only and copied values return through mapped outputs.

## Important APIs/Data Structures
Principal OpenMP constructs are target map(alloc: a) map(from: b). Notable dependencies visible at the source level are assert.h.

## Control Flow
The file is driven by main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Source-level includes: assert.h. Harness directives request: require-effective-target offload_device_nonshared_as.

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
The main risk is narrow coverage: this file exercises a very specific execution shape, so nearby regressions may escape if they do not affect the chosen values, schedule, or target configuration.

## Test/Build Signals
Harness/build directives: require-effective-target offload_device_nonshared_as. Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
