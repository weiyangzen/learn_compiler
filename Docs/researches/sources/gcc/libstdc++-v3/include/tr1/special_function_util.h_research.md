# Research: sources/gcc/libstdc++-v3/include/tr1/special_function_util.h

## Purpose
This internal helper header centralizes numeric constants and NaN-detection helpers used by TR1 special-function implementations in `tr1/cmath`.

## Important APIs/data structures
- `__detail::__floating_point_constant<_Tp>`: declaration hook for type-specific constants.
- `__detail::__numeric_constants<_Tp>`: static functions returning constants such as `pi`, `pi/2`, `1/pi`, `sqrt(2)`, `ln(pi)`, Euler’s constant, and `e`.
- `__detail::__isnan`: wrapper/specializations that select either `std::isnan` or compiler builtins.

## Control flow
- Namespace selection is compile-time only: the header operates in `std` when `_GLIBCXX_USE_STD_SPEC_FUNCS` is set, otherwise in `std::tr1` when `_GLIBCXX_TR1_CMATH` is defined.
- `__isnan` dispatches through preprocessor branches depending on C99 math availability and whether floating-point macros are dynamic.

## Dependencies
- Requires inclusion via `<cmath>` or `<tr1/cmath>`; direct inclusion is rejected by preprocessor logic.
- Depends on `std::isnan` or compiler builtins such as `__builtin_isnanf`.

## Integration points
- Serves as a utility layer for the special functions re-exported through `tr1/math.h` and implemented via `tr1/cmath`.
- Provides shared constants so individual special-function implementations do not duplicate long literal values.

## Risks
- Constant precision and type conversion are centralized here, so any literal issue propagates widely across special functions.
- Namespace selection macros must remain consistent with the surrounding `<cmath>` build configuration.

## Test/build signals
- The explicit `#error` for direct inclusion is a strong build-time contract.
- The file is small but numerically sensitive; tests should verify both constant consumers and NaN handling across `float`, `double`, and `long double`.
