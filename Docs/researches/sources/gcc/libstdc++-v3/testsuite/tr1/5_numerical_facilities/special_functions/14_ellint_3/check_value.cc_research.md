# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/14_ellint_3/check_value.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_43dae6a4b78d_0001: lines 1-5983
- chunk_0b4754adcf2d_0002: lines 5984-6341

## Synthesized Findings

### chunk_43dae6a4b78d_0001 lines 1-5983

# Chunk Research: chunk_43dae6a4b78d_0001

Source: `sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/14_ellint_3/check_value.cc`
Line range: 1-5983

## Scope

This chunk is the opening and most of the generated value table section for the libstdc++ TR1 special-function runtime test `ellint_3`. It contains DejaGNU run directives, copyright/license comments, the test's includes and `VERIFY` selection, and `double` reference datasets `data001` through the visible prefix of `data186`. The file compares libstdc++'s incomplete elliptic integral of the third kind against reference values generated from GSL/Boost; this chunk supplies the bulk of those reference values but stops before the test harness and before the `data186` table is complete.

## APIs And Entry Points

- DejaGNU directives at the top request a C++11 run test and compile with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`, enabling the TR1/special math declarations in `<tr1/cmath>`.
- Public library API under test, visible by intent and comments in this chunk: `std::tr1::ellint_3(k, nu, phi)`. The actual call site is after this range.
- Local test data API: `const testcase_ellint_3<double> dataNNN[10]` plus `const double tolerNNN`. `testcase_ellint_3` is supplied by `specfun_testcase.h` and has fields `f0`, `k`, `nu`, `phi`, and `f`.
- `VERIFY(A)` is conditionally defined in this chunk for `__TEST_DEBUG`; otherwise it is provided by `<testsuite_hooks.h>`. The debug macro prints the current source line and `max_abs_frac`, a variable expected to exist in the later test function's scope.
- No callable function or `main` entry point is defined in lines 1-5983; those are unresolved to later lines.

## Data Coverage

- The datasets are arranged as a parameter grid over elliptic modulus-like argument `k`, characteristic `nu`, and angle `phi`.
- Visible complete tables cover `data001` through `data185`, each with 10 records. `data186` starts at line 5966 and is only partially visible through line 5983.
- `k` values progress in groups of ten tables: `-0.9`, `-0.8`, `-0.7`, `-0.6`, `-0.5`, `-0.4`, `-0.3`, `-0.2`, `-0.1`, `0.0`, `0.1`, `0.2`, `0.3`, `0.4`, `0.5`, `0.6`, `0.7`, `0.8`, and the visible start of `0.9`.
- Within each `k` group, `nu` runs from `0.0` through `0.9` in increments of `0.1`. This chunk fully covers the `k=0.9` cases for `nu=0.0` through `0.4`, and begins `nu=0.5`.
- Each table's ten `phi` samples run from `0` to `pi/2` in 10-degree increments: `0`, `0.17453292519943295`, `0.34906585039886590`, ..., `1.5707963267948966`.
- The first field `f0` is the expected elliptic-integral value. The final field `f` is present but all visible records set it to `0.0`; later control flow uses `f0`, `k`, `nu`, and `phi`.
- Every visible tolerance constant is `2.5000000000000020e-13`. Per-table comments record generation quality statistics such as maximum absolute difference, maximum fractional difference, mean, variance, and standard deviation versus Boost.

## Control Flow

- Lines 1-2 are consumed by the GCC testsuite driver, not by C++ runtime control flow.
- Lines 24-38 establish compile-time dependencies and conditional debug behavior. If `__TEST_DEBUG` is defined, a custom `VERIFY` macro writes diagnostics to `std::cout`; otherwise the normal testsuite hook implementation is used.
- The rest of this chunk is declarative initialization of namespace-scope constants. There are no loops, branches, function calls, dynamic initialization requirements, or mutation in the visible data section.
- The intended later flow is implied by data shape: a templated test helper will iterate each array, compute `std::tr1::ellint_3(data[i].k, data[i].nu, data[i].phi)`, compare it with `data[i].f0`, and verify that the maximum relative error is below the matching `tolerNNN`.

## State And Dependencies

- Persistent state introduced in this chunk is a large set of internal-linkage-by-const namespace-scope arrays and tolerance constants. They are immutable after initialization.
- The arrays depend on `testcase_ellint_3<double>` from `specfun_testcase.h`; field order matters because all records use aggregate initialization.
- `<limits>` is included for later numeric epsilon logic, not directly used in the visible declarations.
- `<tr1/cmath>` provides the special math declarations, but the API call is after this chunk.
- `<testsuite_hooks.h>` supplies the normal `VERIFY` macro and test harness integration outside debug mode.
- In debug mode, `<iostream>` is required, and the custom `VERIFY` macro assumes a local `max_abs_frac` identifier at the call site.
- External reference provenance is documented as GNU Scientific Library generated data with Boost comparison statistics, but there is no runtime dependency on GSL or Boost in this file.

## Risks And Edge Cases

- The chunk boundary splits `data186`: line 5983 contains one row's first line, while the row's `phi`/trailing field, table close, and `toler186` occur after this range. Any per-chunk consumer must not treat `data186` as complete from this report alone.
- Aggregate initialization is order-sensitive. A change to `testcase_ellint_3` field order or record layout would silently reinterpret all numeric literals.
- The test uses a relative-error check in later code, so entries with expected value near zero require special handling. The visible datasets include `phi=0` rows with `f0=0.0`; those are expected to be skipped by the later fractional-error calculation.
- The debug `VERIFY` macro references `max_abs_frac` without taking it as an argument. It only works at call sites that define that exact local variable.
- All visible tolerance constants are uniform despite differing table-specific observed errors. This is easy to maintain but can mask which parameter regions need looser or tighter tolerances.
- Large generated numeric tables are fragile under manual editing. Small transcription, formatting, or precision changes can alter the test's numerical acceptance behavior.
- Positive and negative `k` tables have many symmetric expected values for this function because the implementation likely depends on `k^2`; however, the tables still preserve signed `k` inputs and should not be deduplicated without confirming intended API coverage.

## Unresolved Cross-Chunk References

- Completion of `data186` and definitions of `toler186` through `toler190` are after line 5983.
- The templated `test` function, its use of `std::numeric_limits`, `std::abs`, `std::tr1::ellint_3`, and `VERIFY`, and the `main()` function that invokes all `dataNNN`/`tolerNNN` pairs are outside this chunk.
- The exact runtime assertion policy for zero and near-zero expected values is only inferred from the later harness and is not fully visible in this range.
- The include search path supplying `specfun_testcase.h` and `testsuite_hooks.h` is determined by the GCC testsuite build machinery outside this source file.


### chunk_0b4754adcf2d_0002 lines 5984-6341

# Chunk Research: chunk_0b4754adcf2d_0002

Source: `sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/14_ellint_3/check_value.cc`
Line range: 5984-6341

## Scope

This chunk covers the end of `data186`, all of `data187` through `data190`, the generic `test` template, and the complete `main()` test driver. It is the final chunk of the file: line 6341 closes `main()`.

The file is a libstdc++ testsuite run test for `std::tr1::ellint_3`, the incomplete/complete elliptic integral of the third kind. The top-of-file directives outside this chunk require C++11 mode and define `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## APIs And Types

- `testcase_ellint_3<double>` is the data record type used by this chunk. From `testsuite/util/specfun_testcase.h`, its fields are `f0`, `k`, `nu`, `phi`, and `f`.
- `std::tr1::ellint_3(data[i].k, data[i].nu, data[i].phi)` is the API under test.
- `std::numeric_limits<Ret>::epsilon()` supplies the epsilon threshold used to avoid relative-error division around near-zero values.
- `std::abs` is used for absolute and relative error tracking.
- `VERIFY(max_abs_frac < toler)` is the testsuite assertion hook. In normal testsuite mode it comes from `<testsuite_hooks.h>`; under `__TEST_DEBUG` it is a local diagnostic macro defined earlier in the file.

## Data State

- Lines 5984-5990 finish `data186` and define `toler186`. The declaration and first entries of `data186` are outside this chunk. Visible tail entries cover `k=0.90000000000000013`, `nu=0.50000000000000000`, and the final `phi` values `1.2217304763960306`, `1.3962634015954636`, and `1.5707963267948966`. `toler186` is `2.5000000000000020e-13`.
- Lines 5992-6022 define `data187[10]` and `toler187` for `k=0.90000000000000013`, `nu=0.60000000000000009`. The `phi` grid runs from `0` through `pi/2` in ten samples. The comment records max absolute difference `1.7763568394002505e-15` and max relative difference `4.4914274070443813e-16` against the generated reference.
- Lines 6024-6054 define `data188[10]` and `toler188` for the same `k` with `nu=0.70000000000000007`. The expected values rise from `0` to `4.6985482312992444` at `phi=pi/2`.
- Lines 6056-6086 define `data189[10]` and `toler189` for `nu=0.80000000000000004`. The expected values rise more steeply near `pi/2`, reaching `5.9820740813645727`.
- Lines 6088-6118 define `data190[10]` and `toler190` for `nu=0.90000000000000002`. The expected values reach `8.9942562031858717` at `phi=pi/2`.
- All visible tolerances are the same: `2.5000000000000020e-13`.
- The last field in each testcase initializer is `0.0`, matching the unused `f` field in `testcase_ellint_3`.

## Control Flow

- `test<Ret, Num>` at lines 6120-6145 accepts a fixed-size testcase array by reference and a tolerance.
- It initializes `max_abs_diff` and `max_abs_frac` to `-Ret(1)`, loops over all `Num` entries, computes the actual special-function value, compares it with `data[i].f0`, and updates the maximum absolute difference.
- Relative error is only considered when both expected and actual values are larger than `10 * epsilon` in magnitude. This intentionally skips the first `phi=0` datapoint, where `f0` and `f` are zero.
- Only `max_abs_frac` is asserted against `toler`; `max_abs_diff` is tracked but not asserted except in debug output if the macro prints it elsewhere.
- `main()` at lines 6147-6341 calls `test(dataNNN, tolerNNN)` sequentially for every numbered dataset from `data001` through `data190`, then returns `0`.

## Dependencies

- Earlier chunks define `data001` through the beginning of `data186`, plus their matching `tolerNNN` constants.
- This chunk depends on file-scope includes and macros from the file header: `<limits>`, `<tr1/cmath>`, `<testsuite_hooks.h>` or `<iostream>` in debug mode, and `<specfun_testcase.h>`.
- The DejaGnu directives outside this chunk determine compilation and execution context for the testsuite.
- The generated reference comments say the data was compared to Boost in the per-dataset statistics, while the file header says values were generated by GSL. That provenance mismatch is visible in the file and should be reconciled only at the whole-file level.

## Risks

- Because this chunk starts in the middle of `data186`, local edits around lines 5984-5990 would be risky without checking the previous chunk for the opening declaration and earlier entries.
- The test only verifies relative error. Absolute error is computed but not enforced, so a dataset whose nonzero values are skipped by the epsilon guard could evade the final `VERIFY`. For the visible datasets this is mostly limited to the zero `phi=0` case.
- `max_abs_frac` remains `-1` if every datum is skipped by the epsilon guard. That is not true for these visible arrays, but it is a generic harness behavior.
- The complete integral endpoint `phi=pi/2` has rapidly increasing expected values as `nu` approaches `1`, especially in `data190`; these cases are numerically sensitive and likely motivate the loose `2.5e-13` tolerance.
- `main()` is a long manually generated sequence. Missing or duplicated `test(dataNNN, tolerNNN)` calls would be easy to overlook in review; this chunk shows the tail is present through `data190`.

## Unresolved Cross-Chunk References

- `data186` starts before line 5984; only its final entries and tolerance are visible here.
- `data001` through `data185` and their tolerance constants are referenced by `main()` but defined in earlier chunks.
- The exact definitions of `VERIFY` and testsuite behavior under normal mode are outside this chunk.
- The include path configuration that makes `<specfun_testcase.h>` available is controlled by the surrounding libstdc++ testsuite infrastructure, not by this chunk.

