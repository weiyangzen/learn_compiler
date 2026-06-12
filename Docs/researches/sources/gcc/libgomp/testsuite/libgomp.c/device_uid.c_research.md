# Research: sources/gcc/libgomp/testsuite/libgomp.c/device_uid.c

## Purpose
Checks the bidirectional mapping between device numbers and OpenMP device UIDs, including special handling for the initial device and invalid ids.

## Important APIs/Data Structures
The central structure is the dynamically allocated `strs` table that stores returned UID strings per device and allows uniqueness checks. This file relies more on runtime/library calls or harness directives than on explicit `#pragma omp` syntax in the body. Notable dependencies visible at the source level are stdlib.h, string.h, omp.h.

## Control Flow
The file is driven by main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Source-level includes: stdlib.h, string.h, omp.h.

## Integration Points
The test integrates recently added device-identification APIs with the runtime’s internal device table and any offload plugins that contribute additional devices.

## Risks
The main risk is narrow coverage: this file exercises a very specific execution shape, so nearby regressions may escape if they do not affect the chosen values, schedule, or target configuration.

## Test/Build Signals
Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
