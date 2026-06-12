# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/routine-4.c

## Purpose
Standalone OpenACC runtime/compiler test. It checks `#pragma acc routine` lowering, callability on the device, and clause-specific behavior such as gang/worker/vector/nohost handling. Most of the observable behavior is driven by OpenACC directives embedded directly in the translation unit.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc routine vector`, `#pragma acc loop vector`, `#pragma acc routine worker`, `#pragma acc loop worker`, ... .
- Defined entry points/helpers: `vector`, `worker`, `gang`, `seq`, `main`.
- Important state/macros: `#define M 8`; `#define N 32`; `int i;`; `a[i] -= a[i];`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 11 OpenACC pragma site(s), 15 loop construct(s), and 4 explicit assertion/abort check(s). Helper routines `vector`, `worker`, `gang`, `seq` prepare the state that `main` drives and validates.

## Dependencies
- System headers: `<stdlib.h>`, `<stdio.h>`.

## Integration Points
- OpenACC directive integration: `routine`, `loop`, `parallel`.
- Harness integration: `{ dg-additional-options "-fopt-info-note-omp" }`; `{ dg-additional-options "--param=openacc-privatization=noisy" }`; `{ dg-additional-options "-foffload=-fopt-info-note-omp" }`; `{ dg-additional-options "-foffload=--param=openacc-privatization=noisy" }`.

## Risks
- The test is deliberately binary: any mismatch reaches `assert`, `abort`, or a missing expected diagnostic, so small semantic shifts become immediate regressions.

## Test/Build Signals
- `{ dg-additional-options "-fopt-info-note-omp" }`
- `{ dg-additional-options "--param=openacc-privatization=noisy" }`
- `{ dg-additional-options "-foffload=-fopt-info-note-omp" }`
- `{ dg-additional-options "-foffload=--param=openacc-privatization=noisy" }`
- `{ dg-note {variable 'i' in 'private' clause isn't candidate for adjusting OpenACC privatization level: not addressable} "" { target *-*-* } .-1 }`
- `{ dg-note {variable 'i' in 'private' clause isn't candidate for adjusting OpenACC privatization level: not addressable} "" { target *-*-* } .-1 }`
- Additional DejaGNU directives are present beyond the first 6, mainly refining build options or expected diagnostics.
- Static signal summary: 5 function definition(s), 11 OpenACC pragma site(s), 4 explicit assertion/abort check(s).
