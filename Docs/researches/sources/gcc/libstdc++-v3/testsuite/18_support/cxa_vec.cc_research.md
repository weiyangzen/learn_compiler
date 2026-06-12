# Research: sources/gcc/libstdc++-v3/testsuite/18_support/cxa_vec.cc

## Purpose
This runtime test exercises the low-level `__cxa_vec_*` array construction/destruction support routines through libsupc++ ABI interfaces.

## Important APIs/Data Structures
Important APIs are the `<cxxabi.h>` vector construction/destruction entry points, local ctor/dtor callbacks, and the `test1()`/`test2()` helpers that drive the scenarios. It also uses `setjmp`-style control for failure/cleanup paths.

## Control Flow
The helpers invoke vector-ABI routines with custom ctor/dtor functions to check correct construction counts, destruction behavior, and cleanup handling. `main()` runs both scenarios.

## Dependencies
Dependencies are `<cxxabi.h>`, `<new>`, `<stdlib.h>`, `<setjmp.h>`, and static-linking adjustments for some targets.

## Integration Points
It directly probes the C++ ABI support layer beneath array new/delete operations.

## Risks
ABI-level tests are implementation-specific and can be harder to diagnose than pure standard-library tests, but they are essential for runtime correctness.

## Test/Build Signals
Runtime signal: // { dg-do run }; // { dg-options "-static" { target *-*-mingw* } }.
