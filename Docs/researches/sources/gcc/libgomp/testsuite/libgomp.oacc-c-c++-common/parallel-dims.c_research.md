# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-dims.c

## Purpose
Standalone OpenACC runtime/compiler test. It focuses on `parallel` region and loop partitioning semantics, including canonical loop lowering, partition dimensions, or empty-region behavior. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc routine seq`, `#pragma acc parallel /* { dg-line l_compute[incr c_compute] } */ \`, `#pragma acc loop /* { dg-line l_loop_i[incr c_loop_i] } */ \`, `#pragma acc loop /* { dg-line l_loop_j[incr c_loop_j] } */ \`, ... .
- Runtime/API symbols: `acc_device_default`, `acc_device_host`, `acc_device_nvidia`, `acc_device_radeon`, `acc_gang`, `acc_get_device_type`, `acc_init`, `acc_on_device`, ... .
- Defined entry points/helpers: `acc_gang`, `acc_worker`, `acc_vector`, `main`.
- Important state/macros: `#define N 100`; `#define N 50`; `#define GANGS 0`; `int gangs_actual = GANGS;`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 8 OpenACC pragma site(s), 19 loop construct(s), and 0 explicit assertion/abort check(s). Helper routines `acc_gang`, `acc_worker`, `acc_vector` prepare the state that `main` drives and validates.

## Dependencies
- System headers: `<limits.h>`, `<openacc.h>`, `<gomp-constants.h>`.

## Integration Points
- OpenACC directive integration: `routine`, `parallel`, `loop`, `kernels`, `serial`.
- OpenACC runtime integration: `acc_device_default`, `acc_device_host`, `acc_device_nvidia`, `acc_device_radeon`, `acc_gang`, `acc_get_device_type`, `acc_init`, `acc_on_device`, ... .
- Harness integration: `{ dg-additional-options "-DEXPENSIVE" { target run_expensive_tests } }`; `{ dg-additional-options "--param=openacc-kernels=decompose" }`; `{ dg-additional-options "-fopt-info-all-omp" }`; `{ dg-additional-options "-foffload=-fopt-info-all-omp" }`; ... .

## Risks
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.

## Test/Build Signals
- `{ dg-additional-options "-DEXPENSIVE" { target run_expensive_tests } }`
- `{ dg-additional-options "--param=openacc-kernels=decompose" }`
- `{ dg-additional-options "-fopt-info-all-omp" }`
- `{ dg-additional-options "-foffload=-fopt-info-all-omp" }`
- `{ dg-additional-options "--param=openacc-privatization=noisy" }`
- `{ dg-additional-options "-foffload=--param=openacc-privatization=noisy" }`
- Additional DejaGNU directives are present beyond the first 6, mainly refining build options or expected diagnostics.
- Static signal summary: 4 function definition(s), 8 OpenACC pragma site(s), 0 explicit assertion/abort check(s).
