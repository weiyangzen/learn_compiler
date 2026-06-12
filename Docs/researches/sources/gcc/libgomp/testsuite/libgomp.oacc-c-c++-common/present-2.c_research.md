# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/present-2.c

## Purpose
Standalone OpenACC runtime/compiler test. It exercises present-clause and mapped-memory semantics, including expected runtime failures when host pointers are not actually present on the device. Most of the observable behavior is driven by OpenACC directives embedded directly in the translation unit.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc data copyin(a[0:N]) copyout(b[0:N])`, `#pragma acc parallel present(a[0:N])`.
- Defined entry points/helpers: `main`.
- Important state/macros: `int N = 8;`; `float *a, *b;`; `int i;`; `a[i] = 4.0;`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 2 OpenACC pragma site(s), 3 loop construct(s), and 2 explicit assertion/abort check(s).

## Dependencies
- System headers: `<openacc.h>`, `<stdlib.h>`.

## Integration Points
- OpenACC directive integration: `data`, `parallel`.
- Harness integration: `{ dg-do run }`; `{ dg-skip-if "" { *-*-* } { "*" } { "-DACC_MEM_SHARED=0" } }`.

## Risks
- Floating-point or complex-value checks rely on exact results in several cases, so backend reduction order or math-mode changes can surface as hard test failures.
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.
- Mapping/presence tests are tightly coupled to libgomp reference-count and descriptor bookkeeping, so small runtime ownership changes can alter pass/fail behavior.

## Test/Build Signals
- `{ dg-do run }`
- `{ dg-skip-if "" { *-*-* } { "*" } { "-DACC_MEM_SHARED=0" } }`
- Static signal summary: 1 function definition(s), 2 OpenACC pragma site(s), 2 explicit assertion/abort check(s).
