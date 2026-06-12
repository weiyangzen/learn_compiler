# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/routine-1.c

## Purpose
Standalone OpenACC runtime/compiler test. It checks `#pragma acc routine` lowering, callability on the device, and clause-specific behavior such as gang/worker/vector/nohost handling. Most of the observable behavior is driven by OpenACC directives embedded directly in the translation unit.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc routine`, `#pragma acc parallel loop async copyout(s[0:n]) seq`, `#pragma acc parallel loop async copyout(g[0:n]) gang`, `#pragma acc parallel loop async copyout(w[0:n]) worker`, ... .
- Defined entry points/helpers: `main`.
- Important state/macros: `int *s, *g, *w, *v, *gw, *gv, *wv, *gwv, i, n = 10;`.

## Control Flow
The translation unit is executable and centers on `main`. It contains 10 OpenACC pragma site(s), 16 loop construct(s), and 8 explicit assertion/abort check(s).

## Dependencies
- System headers: `<stdlib.h>`.

## Integration Points
- OpenACC directive integration: `routine`, `parallel`, `wait`.

## Risks
- The test is deliberately binary: any mismatch reaches `assert`, `abort`, or a missing expected diagnostic, so small semantic shifts become immediate regressions.

## Test/Build Signals
- No DejaGNU directives live in this file itself; build/run expectations are inherited from the including or companion test source.
- Static signal summary: 1 function definition(s), 10 OpenACC pragma site(s), 8 explicit assertion/abort check(s).
