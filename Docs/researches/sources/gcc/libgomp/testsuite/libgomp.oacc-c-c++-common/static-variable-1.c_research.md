# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/static-variable-1.c

## Purpose
Standalone OpenACC runtime/compiler test. It targets a specific runtime semantic edge case around host execution selection or static storage handling. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc parallel \`, `#pragma acc atomic capture`, `#pragma acc routine gang`, `#pragma acc data \`, ... .
- Runtime/API symbols: `acc_device_host`, `acc_get_device_type`.
- Defined entry points/helpers: `t0_c`, `t0_r_r`, `t0_r`, `t1_c`, `t1_r2_r`, `t1_r2`, `t2_r`, `t2`, ... .
- Important state/macros: `#define IF_DEBUG if (0)`; `int result = 0;`; `int num_gangs_actual = -1;`; `int tmp;`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 7 OpenACC pragma site(s), 9 loop construct(s), and 19 explicit assertion/abort check(s). Helper routines `t0_c`, `t0_r_r`, `t0_r`, `t1_c`, `t1_r2_r`, `t1_r2`, ... prepare the state that `main` drives and validates.

## Dependencies
- System headers: `<assert.h>`, `<string.h>`, `<openacc.h>`, `<gomp-constants.h>`.

## Integration Points
- OpenACC directive integration: `parallel`, `atomic`, `routine`, `data`, `wait`.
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
- `{ dg-note {variable 'var' declared in block isn't candidate for adjusting OpenACC privatization level: static} "" { target *-*-* } .-3 }`
- Additional DejaGNU directives are present beyond the first 6, mainly refining build options or expected diagnostics.
- Static signal summary: 12 function definition(s), 7 OpenACC pragma site(s), 19 explicit assertion/abort check(s).
