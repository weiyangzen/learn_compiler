# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/08_cyl_bessel_j/check_value.cc

## Purpose
This is the runtime accuracy test for `std::cyl_bessel_j`. It validates libstdc++'s cylindrical Bessel J implementation against precomputed reference tables across small and large arguments, multiple fractional and integral orders, and an additional far-field sweep for order 100.

## Important APIs and Data Structures
- `std::cyl_bessel_j(nu, x)` is the function under test.
- `testcase_cyl_bessel_j<double>` from `specfun_testcase.h` stores reference output `f0` plus inputs `nu` and `x`.
- Dataset arrays `data007` through `data027` hold 21 samples each, paired with per-dataset tolerances such as `toler007`.
- `VERIFY` comes either from `testsuite_hooks.h` or a local debug macro under `__TEST_DEBUG`.

## Control Flow
The file is table-driven. `main()` calls `test(...)` once per dataset. `test(...)` iterates through each sample, evaluates `std::cyl_bessel_j`, tracks maximum absolute difference and maximum relative difference, and only forms a relative error when both the reference and computed values are larger than `10 * epsilon`. The final assertion checks `max_abs_frac < toler`.

## Dependencies
- `<cmath>` for `std::cyl_bessel_j` and `std::abs`.
- `<limits>` for machine epsilon.
- `specfun_testcase.h` for the test-case struct.
- `testsuite_hooks.h` for the normal `VERIFY` harness path.
- DejaGNU directives require a C++11 run and define `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This plugs into the libstdc++ special-functions testsuite and exercises the opt-in TR1-style math-special-function surface enabled by `__STDCPP_WANT_MATH_SPEC_FUNCS__`. The value tables are the only oracle here, so this file integrates tightly with the generated numeric baselines embedded in source.

## Risks
- The test only checks the maximum relative error, even though it also computes `max_abs_diff`; near-zero regressions can be underrepresented.
- Reference data is baked into source, so regenerating or auditing provenance is manual.
- Coverage is broad but still sampled; unsupported regions outside these `nu` and `x` grids can regress unnoticed.
- The debug `VERIFY` path prints diagnostics but does not terminate, which can hide multi-failure behavior when used interactively.

## Test/Build Signals
- `// { dg-do run { target c++11 } }` marks this as a runtime test.
- `// { dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__" }` is a hard requirement for the APIs to be visible.
- Dataset comments expose expected error scale and provenance metadata, which are useful maintenance signals when tolerances need adjustment.

