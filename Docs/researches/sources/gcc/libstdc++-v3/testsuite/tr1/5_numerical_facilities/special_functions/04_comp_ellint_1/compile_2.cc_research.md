# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/04_comp_ellint_1/compile_2.cc

## Purpose
This is the C-header counterpart to the TR1 compile test, checking that complete elliptic integral symbols are reachable through `<tr1/math.h>`.

## Important APIs/Data Structures
- Global-namespace `comp_ellint_1`
- `comp_ellint_1f`
- `comp_ellint_1l`
- Three local scalars (`kf`, `kd`, `kl`) exercise the float-family entry points.

## Control Flow
- `test01` initializes representative inputs.
- It issues five direct calls covering the generic and suffixed functions.
- Successful compilation is the entire test objective.

## Dependencies
- `<tr1/math.h>` provides the C-style TR1 declarations in the global namespace.

## Integration Points
- Confirms the C-compatible TR1 header remains wired up in parallel with the C++ header form.
- Helps catch namespace or declaration regressions that would not appear in `<tr1/cmath>` tests.

## Risks
- Like the other compile-only tests, it cannot detect wrong results or runtime crashes.
- It assumes the presence of the global names but does not verify subtle signature details beyond basic callability.

## Test/Build Signals
- `// { dg-do compile }` means translation success is the only required signal.
- The absence of a runtime harness is intentional and consistent with header-surface validation.
