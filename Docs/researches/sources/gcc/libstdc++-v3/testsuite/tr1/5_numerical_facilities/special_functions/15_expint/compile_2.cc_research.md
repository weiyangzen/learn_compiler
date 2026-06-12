# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/15_expint/compile_2.cc

## Purpose
This compile-only test verifies the `<tr1/math.h>` exposure path for the TR1 exponential integral functions. It checks that the C-style header provides callable unqualified names for all three floating precisions.

## Important APIs/data structures
- `expint`, `expintf`, `expintl`: unqualified APIs expected from `<tr1/math.h>`.
- Local `float`, `double`, and `long double` inputs.

## Control flow
`test01()` creates three scalar inputs, calls each unqualified function, and returns. The file has no assertions and no entry point, so only successful parsing and overload resolution matter.

## Dependencies
- `<tr1/math.h>`.
- `dg-do compile` test harness directive.

## Integration points
This test complements the `<tr1/cmath>` version and confirms that the alternate public header continues to surface the same special-function family. It is part of the compatibility coverage for TR1 math APIs.

## Risks
- Runtime correctness is completely untested.
- The file checks only direct invocation syntax and not namespace hygiene or interactions with user declarations.
- If the header keeps declarations but changes semantics, this file will remain green.

## Test/build signals
- Compile-only status makes this a header-contract check.
- The paired structure with `compile.cc` signals that header exposure parity is an explicit coverage goal in this directory.
