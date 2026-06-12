# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/20_riemann_zeta/compile.cc

## Purpose
Compile-only smoke test for Riemann zeta TR1 special-function entry points through `<tr1/cmath>`. It verifies that the `std::tr1` overload set is declared and callable for `float`, `double`, and `long double`.

## Important APIs/Data Structures
The key APIs are `std::tr1::riemann_zeta`, `std::tr1::riemann_zetaf`, `std::tr1::riemann_zetal`. The test uses one `test01()` helper with scalar sample inputs only; there are no custom structs or assertions.

## Control Flow
`test01()` creates representative input scalars, calls each overload family once, and returns. There is no `main()` because successful compilation is the whole acceptance criterion.

## Dependencies
Dependencies are `<tr1/cmath>` and the compiler-visible TR1 declarations behind them.

## Integration Points
This sits in the libstdc++ TR1 testsuite and exercises the exported namespace surface for `20_riemann_zeta`. It is paired with runtime tests in sibling files and with the C-header variant in `compile_2.cc`.

## Risks
This only proves declaration visibility and overload resolution. It does not check correctness, edge handling, ABI details, or whether the linked implementation matches the declaration contract.

## Test/Build Signals
DejaGnu directives are `dg-do compile `. A passing signal is a clean compile with no runtime stage.
