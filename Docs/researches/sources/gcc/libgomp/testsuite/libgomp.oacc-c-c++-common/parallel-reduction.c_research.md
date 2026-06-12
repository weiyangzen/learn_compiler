# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/parallel-reduction.c

## Purpose
Standalone OpenACC runtime/compiler test. It validates reduction lowering and result merging across OpenACC `parallel`, `loop`, gang/worker/vector, or scalar operator variants. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc data copy (dummy)`, `#pragma acc parallel num_gangs (N) reduction (+:s1) copy(s1)`, `#pragma acc parallel num_gangs (10) reduction (+:s1, s2) copy(s1, s2)`, `#pragma acc parallel num_gangs (10) reduction (+:s1) copy(s1)`, ... .
- Runtime/API symbols: `acc_device_host`, `acc_get_device_type`.
- Defined entry points/helpers: `main`.
- Important state/macros: `#define N 10`; `int s1 = 0, s2 = 0;`; `int i;`; `int dummy = 0;`.

## Control Flow
The translation unit is executable and centers on `main`. It contains 5 OpenACC pragma site(s), 1 loop construct(s), and 7 explicit assertion/abort check(s).

## Dependencies
- System headers: `<stdlib.h>`, `<openacc.h>`.

## Integration Points
- OpenACC directive integration: `data`, `parallel`, `loop`.
- OpenACC runtime integration: `acc_device_host`, `acc_get_device_type`.
- Harness integration: `{ dg-additional-options "-fopt-info-note-omp" }`; `{ dg-additional-options "--param=openacc-privatization=noisy" }`; `{ dg-additional-options "-foffload=-fopt-info-note-omp" }`; `{ dg-additional-options "-foffload=--param=openacc-privatization=noisy" }`; ... .

## Risks
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.

## Test/Build Signals
- `{ dg-additional-options "-fopt-info-note-omp" }`
- `{ dg-additional-options "--param=openacc-privatization=noisy" }`
- `{ dg-additional-options "-foffload=-fopt-info-note-omp" }`
- `{ dg-additional-options "-foffload=--param=openacc-privatization=noisy" }`
- `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting`
- `{ dg-bogus "warning: region is gang partitioned but does not contain gang partitioned code" "TODO 'reduction'" { xfail *-*-* } .-1 }`
- Additional DejaGNU directives are present beyond the first 6, mainly refining build options or expected diagnostics.
- Static signal summary: 1 function definition(s), 5 OpenACC pragma site(s), 7 explicit assertion/abort check(s).
