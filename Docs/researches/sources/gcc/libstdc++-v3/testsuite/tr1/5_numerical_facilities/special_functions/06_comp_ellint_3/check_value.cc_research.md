# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/06_comp_ellint_3/check_value.cc

## Purpose
This is the main accuracy test for `std::tr1::comp_ellint_3`, validating the complete elliptic integral of the third kind over a two-parameter grid.

## Important APIs/Data Structures
- `std::tr1::comp_ellint_3(k, nu)` is the function under test.
- `testcase_comp_ellint_3<double>` from `specfun_testcase.h` stores `f0`, `k`, `nu`, and an unused trailing `0.0`.
- Nineteen arrays `data001` through `data019` each hold 10 cases, and each has its own `tolerNNN` constant.
- `VERIFY`, `std::numeric_limits<Ret>::epsilon()`, and `std::abs` implement the error gate.

## Control Flow
- The file defines datasets for `k` values from `-0.9` through `0.9` in steps of `0.1`.
- Within each dataset, `nu` ranges from `0.0` to `0.9` in steps of `0.1`, yielding 190 total reference points.
- The templated `test` loop computes the function value, tracks maximum absolute and relative error, and compares the worst relative error against a uniform tolerance of `2.5e-13`.
- `main` invokes `test` for all 19 datasets in sequence.

## Dependencies
- `<limits>`
- `<tr1/cmath>`
- `<testsuite_hooks.h>` or the debug-only local `VERIFY`
- `<specfun_testcase.h>`

## Integration Points
- Like the other special-function value tests, this is a DejaGnu runtime test gated by `__STDCPP_WANT_MATH_SPEC_FUNCS__`.
- It is the broadest `comp_ellint_3` coverage in this work item because it spans both the modulus-like `k` dimension and the characteristic `nu` dimension.

## Risks
- Only `double` reference data is checked even though the API surface also includes `float` and `long double`.
- The parameter sweep stops at `0.9`, so behavior close to the singular region beyond those values is not exercised.
- The file relies on precomputed tables; if the implementation changes branch behavior in hard regions, the test can only detect disagreement, not explain it.

## Test/Build Signals
- `// { dg-do run { target c++11 } }` requires execution under C++11.
- `// { dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__" }` enables the special-function declarations.
- All datasets use the same tight tolerance, so this file is a high-sensitivity numerical regression signal.
