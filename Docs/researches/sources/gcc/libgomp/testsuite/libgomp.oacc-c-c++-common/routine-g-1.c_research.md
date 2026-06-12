# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/routine-g-1.c

## Purpose
Standalone OpenACC runtime/compiler test. It checks `#pragma acc routine` lowering, callability on the device, and clause-specific behavior such as gang/worker/vector/nohost handling. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc routine gang`, `#pragma acc loop gang`, `#pragma acc parallel num_gangs(32) copy(ary) copy(ondev)`.
- Runtime/API symbols: `acc_device_not_host`, `acc_on_device`.
- Defined entry points/helpers: `main`.
- Important state/macros: `#define N (32*32*32+17)`; `int g, w, v;`; `ary[ix] = ix;`; `int ary[N];`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 3 OpenACC pragma site(s), 3 loop construct(s), and 0 explicit assertion/abort check(s).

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
- `{ dg-warning "region is worker partitioned but does not contain worker partitioned code" "" { target *-*-* } .-1 }`
- `{ dg-warning "region is vector partitioned but does not contain vector partitioned code" "" { target *-*-* } .-2 }`
- Static signal summary: 1 function definition(s), 3 OpenACC pragma site(s), 0 explicit assertion/abort check(s).
