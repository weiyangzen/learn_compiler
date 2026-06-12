# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/routine-wv-2.c

## Purpose
Standalone OpenACC runtime/compiler test. It checks `#pragma acc routine` lowering, callability on the device, and clause-specific behavior such as gang/worker/vector/nohost handling. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc routine worker`, `#pragma acc loop worker`, `#pragma acc loop vector`, `#pragma acc parallel num_workers(nw) vector_length (NUM_VECTORS) copy (ary)`.
- Runtime/API symbols: `acc_device_not_host`, `acc_on_device`.
- Defined entry points/helpers: `WorkVec`, `DoWorkVec`, `main`.
- Important state/macros: `#define NUM_WORKERS 16`; `#define NUM_VECTORS 1`; `#define NUM_VECTORS 32`; `#define WIDTH 64`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 4 OpenACC pragma site(s), 7 loop construct(s), and 0 explicit assertion/abort check(s). Helper routines `WorkVec`, `DoWorkVec` prepare the state that `main` drives and validates.

## Dependencies
- System headers: `<stdio.h>`, `<openacc.h>`, `<gomp-constants.h>`.

## Integration Points
- OpenACC directive integration: `routine`, `loop`, `parallel`.
- OpenACC runtime integration: `acc_device_not_host`, `acc_on_device`.
- Harness integration: `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting`.

## Risks
- The test is deliberately binary: any mismatch reaches `assert`, `abort`, or a missing expected diagnostic, so small semantic shifts become immediate regressions.

## Test/Build Signals
- `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting`
- `{ dg-warning "region contains vector partitioned code but is not vector partitioned" "" { target openacc_radeon_accel_selected } .-1 }`
- Static signal summary: 3 function definition(s), 4 OpenACC pragma site(s), 0 explicit assertion/abort check(s).
