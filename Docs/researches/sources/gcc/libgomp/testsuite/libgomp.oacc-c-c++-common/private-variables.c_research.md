# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/private-variables.c

## Purpose
Standalone OpenACC runtime/compiler test. It probes privatization semantics for scalars, arrays, or atomics inside offloaded regions. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc parallel copy(arr) num_gangs(32) num_workers(8) vector_length(32) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop gang(static:1) /* { dg-line l_loop[incr c_loop] } */`, `#pragma acc parallel copy(arr) num_gangs(32) num_workers(32) vector_length(32) /* { dg-line l_compute[incr c_compute] } */`, `#pragma acc loop gang /* { dg-line l_loop[incr c_loop] } */`, ... .
- Runtime/API symbols: `acc_device_host`, `acc_on_device`.
- Defined entry points/helpers: `local_g_1`, `local_w_1`, `local_w_2`, `local_w_3`, `local_w_4`, `local_w_5`, `loop_g_1`, `loop_g_2`, ... .
- Important state/macros: `typedef struct {`; `int x, y;`; `int x, y, z;`; `int attr[13];`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 14 OpenACC pragma site(s), 145 loop construct(s), and 23 explicit assertion/abort check(s). Helper routines `local_g_1`, `local_w_1`, `local_w_2`, `local_w_3`, `local_w_4`, `local_w_5`, ... prepare the state that `main` drives and validates.

## Dependencies
- System headers: `<assert.h>`, `<openacc.h>`.

## Integration Points
- OpenACC directive integration: `parallel`, `loop`.
- OpenACC runtime integration: `acc_device_host`, `acc_on_device`.
- Harness integration: `{ dg-additional-options "-fopt-info-note-omp" }`; `{ dg-additional-options "--param=openacc-privatization=noisy" }`; `{ dg-additional-options "-foffload=-fopt-info-note-omp" }`; `{ dg-additional-options "-foffload=--param=openacc-privatization=noisy" }`; ... .

## Risks
- The test is deliberately binary: any mismatch reaches `assert`, `abort`, or a missing expected diagnostic, so small semantic shifts become immediate regressions.

## Test/Build Signals
- `{ dg-additional-options "-fopt-info-note-omp" }`
- `{ dg-additional-options "--param=openacc-privatization=noisy" }`
- `{ dg-additional-options "-foffload=-fopt-info-note-omp" }`
- `{ dg-additional-options "-foffload=--param=openacc-privatization=noisy" }`
- `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting`
- `{ dg-line l_dummy[variable c_compute 0 c_loop 0] }`
- Additional DejaGNU directives are present beyond the first 6, mainly refining build options or expected diagnostics.
- Static signal summary: 24 function definition(s), 14 OpenACC pragma site(s), 23 explicit assertion/abort check(s).
