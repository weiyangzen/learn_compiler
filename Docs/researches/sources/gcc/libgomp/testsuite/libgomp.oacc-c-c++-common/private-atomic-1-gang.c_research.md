# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/private-atomic-1-gang.c

## Purpose
Standalone OpenACC runtime/compiler test. It probes privatization semantics for scalars, arrays, or atomics inside offloaded regions. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc parallel num_gangs(1444) num_workers(32) reduction(+: ret) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop worker /* { dg-line l_loop[incr c_loop] } */`, `#pragma acc atomic update`, `#pragma acc parallel num_gangs(1414) vector_length(32) reduction(+: ret) /* { dg-line l_compute[incr c_compute] } */`, ... .
- Runtime/API symbols: `acc_device_host`, `acc_get_device_type`.
- Defined entry points/helpers: `main`.
- Important state/macros: `int ret;`; `int w = -22;`; `int v = 10;`; `int v = -222;`.

## Control Flow
The translation unit is executable and centers on `main`. It contains 6 OpenACC pragma site(s), 2 loop construct(s), and 6 explicit assertion/abort check(s).

## Dependencies
- System headers: `<assert.h>`, `<openacc.h>`.

## Integration Points
- OpenACC directive integration: `parallel`, `loop`, `atomic`.
- OpenACC runtime integration: `acc_device_host`, `acc_get_device_type`.
- Harness integration: `{ dg-additional-options "-fopt-info-note-omp" }`; `{ dg-additional-options "--param=openacc-privatization=noisy" }`; `{ dg-additional-options "-foffload=-fopt-info-note-omp" }`; `{ dg-additional-options "-foffload=--param=openacc-privatization=noisy" }`.

## Risks
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.

## Test/Build Signals
- `{ dg-additional-options "-fopt-info-note-omp" }`
- `{ dg-additional-options "--param=openacc-privatization=noisy" }`
- `{ dg-additional-options "-foffload=-fopt-info-note-omp" }`
- `{ dg-additional-options "-foffload=--param=openacc-privatization=noisy" }`
- `{ dg-line l_dummy[variable c_compute 0 c_loop 0] }`
- `{ dg-message "dummy" "" { target iN-VAl-Id } l_dummy } to avoid`
- Additional DejaGNU directives are present beyond the first 6, mainly refining build options or expected diagnostics.
- Static signal summary: 1 function definition(s), 6 OpenACC pragma site(s), 6 explicit assertion/abort check(s).
