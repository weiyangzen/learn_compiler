# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/struct-1.c

## Purpose
Standalone OpenACC runtime/compiler test. It exercises structure layout, mapping, and copy/copyout behavior across OpenACC regions. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc enter data copyin(s.a, s.b)`, `#pragma acc enter data copyin(s.b)`, `#pragma acc enter data copyin(s.a)`, `#pragma acc parallel \`, ... .
- Runtime/API symbols: `acc_copyin`, `acc_copyout`, `acc_copyout_finalize`, `acc_is_present`.
- Defined entry points/helpers: `test`, `main`.
- Important state/macros: `struct s`; `float b;`; `struct s s = { .a = 73, .b = -22 };`.

## Control Flow
The translation unit is executable and centers on `main`. It contains 8 OpenACC pragma site(s), 1 loop construct(s), and 42 explicit assertion/abort check(s). Helper routines `test` prepare the state that `main` drives and validates.

## Dependencies
- System headers: `<assert.h>`, `<stdbool.h>`, `<openacc.h>`.

## Integration Points
- OpenACC directive integration: `enter`, `parallel`, `exit`.
- OpenACC runtime integration: `acc_copyin`, `acc_copyout`, `acc_copyout_finalize`, `acc_is_present`.

## Risks
- Floating-point or complex-value checks rely on exact results in several cases, so backend reduction order or math-mode changes can surface as hard test failures.
- Mapping/presence tests are tightly coupled to libgomp reference-count and descriptor bookkeeping, so small runtime ownership changes can alter pass/fail behavior.

## Test/Build Signals
- No DejaGNU directives live in this file itself; build/run expectations are inherited from the including or companion test source.
- Static signal summary: 2 function definition(s), 8 OpenACC pragma site(s), 42 explicit assertion/abort check(s).
