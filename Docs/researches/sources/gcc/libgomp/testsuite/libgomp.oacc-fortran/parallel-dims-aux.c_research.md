# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-fortran/parallel-dims-aux.c

## Purpose
Supplies small C helpers used by the Fortran `parallel-dims.f90` test to query current OpenACC gang, worker, and vector IDs on the device.

## Important APIs/Data Structures
Defines three `#pragma acc routine seq` functions: `acc_gang()`, `acc_worker()`, and `acc_vector()`. Each returns `__builtin_goacc_parlevel_id(...)` for the corresponding `GOMP_DIM_*` constant from `<gomp-constants.h>`.

## Control Flow
Each function is a direct one-line wrapper around the builtin. There is no `main`; the translation unit exists to be linked into a Fortran test binary.

## Dependencies
Depends on OpenACC routine support, `gomp-constants.h`, and GCC's `__builtin_goacc_parlevel_id`. The comment notes it was copied from the C/C++ common `parallel-dims.c` test.

## Integration Points
Bridges Fortran tests to C-level builtins that expose runtime execution geometry, avoiding the need to duplicate that builtin knowledge in Fortran source.

## Risks
If the builtin semantics or `GOMP_DIM_*` constants change, this helper and its Fortran caller must stay synchronized. Because the functions are sequential routines, misuse in a non-device context could produce meaningless IDs.

## Test/Build Signals
No local test directives. Successful integration is measured by the Fortran test that calls these helpers and compares returned dimension IDs to expected values.
