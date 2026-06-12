# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/self-1.c

## Purpose
Standalone OpenACC runtime/compiler test. It targets a specific runtime semantic edge case around host execution selection or static storage handling. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc parallel copyin(a[0:N]) copyout(b[0:N]) self(0)`, `#pragma acc parallel self(1)`, `#pragma acc parallel copyin(a[0:N]) copyout(b[0:N]) self(!one)`, `#pragma acc parallel self(!zero)`, ... .
- Runtime/API symbols: `acc_device_host`, `acc_free`, `acc_is_present`, `acc_malloc`, `acc_map_data`, `acc_on_device`, `acc_unmap_data`.
- Defined entry points/helpers: `main`.
- Important state/macros: `#define N 32`; `float *a, *b, *d_a, *d_b, exp, exp2;`; `int i;`; `int n;`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 49 OpenACC pragma site(s), 95 loop construct(s), and 48 explicit assertion/abort check(s).

## Dependencies
- System headers: `<openacc.h>`, `<stdlib.h>`, `<stdbool.h>`.

## Integration Points
- OpenACC directive integration: `parallel`, `update`, `data`, `enter`, `exit`, `kernels`.
- OpenACC runtime integration: `acc_device_host`, `acc_free`, `acc_is_present`, `acc_malloc`, `acc_map_data`, `acc_on_device`, `acc_unmap_data`.

## Risks
- Floating-point or complex-value checks rely on exact results in several cases, so backend reduction order or math-mode changes can surface as hard test failures.
- Mapping/presence tests are tightly coupled to libgomp reference-count and descriptor bookkeeping, so small runtime ownership changes can alter pass/fail behavior.

## Test/Build Signals
- No DejaGNU directives live in this file itself; build/run expectations are inherited from the including or companion test source.
- Static signal summary: 1 function definition(s), 49 OpenACC pragma site(s), 48 explicit assertion/abort check(s).
