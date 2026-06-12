# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/18_riemann_zeta/check_value.cc

## Purpose
This is the table-driven numeric validation for `std::riemann_zeta`. It compares implementation output with GSL-generated data across two datasets: `data001[55]` and `data002[145]`.

## Important APIs/Data Structures
- `testcase_riemann_zeta<double>` arrays `data001` and `data002`
- `std::riemann_zeta`
- Tolerances `toler001` and `toler002`, both `2.5e-13`
- Compile-time fallback macro `MAX_ITERATIONS`, defined as the full size of `data001` unless overridden
- `VERIFY`, `max_abs_diff`, `max_abs_frac`

## Control Flow
The templated `test` helper loops over `num_datum = MAX_ITERATIONS`, evaluates `std::riemann_zeta(data[i].s)`, compares to `f0`, updates absolute and fractional maxima, and verifies the fractional maximum is below tolerance. `main()` runs the helper for both datasets. A DejaGNU additional option sets `MAX_ITERATIONS=5` on simulator targets, reducing runtime cost.

## Dependencies
- `<limits>`, `<cmath>`
- `<specfun_testcase.h>`
- `<testsuite_hooks.h>` or debug `iostream`
- `dg-do run { target c++11 }`
- `dg-additional-options "-DMAX_ITERATIONS=5" { target simulator }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file is the primary semantic accuracy test for `riemann_zeta` in the libstdc++ suite. It integrates with shared testcase infrastructure and contains the only simulator-specific iteration throttling among the listed files.

## Risks
- `MAX_ITERATIONS` is derived from `data001` size, so overriding it globally also truncates `data002`; that is intentional for simulator speed but reduces coverage.
- Only the generic `std::riemann_zeta` runtime path is checked.
- Pole and near-pole behavior may be sensitive to the chosen sample points and tolerances.

## Test/Build Signals
- Expected action: successful runtime validation under full iteration counts, or truncated counts on simulator targets.
- Failure indicates numerical mismatch against the reference data, potentially in analytic continuation or series/acceleration logic.
