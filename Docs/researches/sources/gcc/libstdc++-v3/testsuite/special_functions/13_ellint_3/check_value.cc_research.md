# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/13_ellint_3/check_value.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c3cc2e581966_0001: lines 1-5983
- chunk_1ad9449c4ee5_0002: lines 5984-6341

## Synthesized Findings

### chunk_c3cc2e581966_0001 lines 1-5983

# Chunk Research: chunk_c3cc2e581966_0001

Source path: `sources/gcc/libstdc++-v3/testsuite/special_functions/13_ellint_3/check_value.cc`
Line range: 1-5983

## Scope

This chunk is the opening and bulk of a generated libstdc++ special-functions conformance test for `std::ellint_3`, the incomplete elliptic integral of the third kind. It contains DejaGnu directives, includes, optional debug `VERIFY` behavior, and almost all static test vectors for the file. The executable test harness and `main` are outside this line range.

## APIs and Data Defined

- DejaGnu metadata at lines 1-2 declares this as a C++11 run test and enables special math functions with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`.
- Includes:
  - `<limits>` and `<cmath>` provide numeric epsilon, `std::abs`, and eventually `std::ellint_3`.
  - `<testsuite_hooks.h>` supplies the normal libstdc++ `VERIFY` macro when `__TEST_DEBUG` is not defined.
  - `<iostream>` and a local debug `VERIFY(A)` macro are used only under `__TEST_DEBUG`.
  - `<specfun_testcase.h>` supplies `testcase_ellint_3<T>`, whose visible layout elsewhere in the testsuite is `{ f0, k, nu, phi, f }`.
- Static data:
  - `data001` through `data185` are complete `const testcase_ellint_3<double>[10]` arrays.
  - `toler001` through `toler185` are complete `const double` tolerances, all set to `2.5000000000000020e-13`.
  - `data186` starts at line 5966 for `k=0.90000000000000013, nu=0.5`, but the chunk ends on line 5983 in the middle of its eighth initializer. Its closing entries, closing brace, and `toler186` are in the next chunk.

Each testcase entry stores the expected result `f0`, the modulus `k`, the characteristic `nu`, the amplitude `phi`, and an unused final field currently initialized to `0.0`. The ten amplitudes per complete dataset are the regular grid from `0` through `pi/2` in 10-degree steps: `0`, `0.17453292519943295`, ..., `1.5707963267948966`.

## Control Flow

There is no executable loop or function body in this chunk except preprocessor selection for debug versus normal verification. Runtime control flow is implied by the data contract: later code will call a templated `test` helper over each `dataNNN` array and compare `std::ellint_3(k, nu, phi)` against `f0`.

The chunk-level control shape is therefore:

1. Compile under the libstdc++ testsuite with C++11 and the special-functions opt-in macro.
2. Select either the normal testsuite `VERIFY` or the debug-printing `VERIFY`.
3. Define ordered oracle tables grouped by `(k, nu)`.
4. Defer all iteration, comparison, and failure reporting to later lines.

## State and Dataset Coverage

The data grid visible in this chunk covers:

- Complete `k` groups for `k=-0.9, -0.8, -0.7, -0.6, -0.5, -0.4, -0.3, -0.2, -0.1, 0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8`, each with `nu=0.0` through `0.9`.
- Partial `k=0.9` coverage:
  - Complete `nu=0.0` through `0.4` as `data181` through `data185`.
  - Partial `nu=0.5` as `data186`, cut by the chunk boundary.

The comments before each dataset record generation statistics against Boost/GSL-derived reference values: maximum absolute error, maximum relative error, mean difference, variance, and standard deviation. The complete datasets in this range report very small reference differences, usually around double precision roundoff, while the common acceptance tolerance is much looser at `2.5e-13`.

No mutable global state is defined. All test vectors and tolerances are internal-linkage-by-const global data in this translation unit.

## Dependencies

- Depends on the libstdc++ testsuite harness for `VERIFY` and DejaGnu execution.
- Depends on `specfun_testcase.h` for the `testcase_ellint_3<double>` record type and field ordering.
- Depends on the C++ standard library implementation under test for `std::ellint_3`.
- The comments state that values are compared against GNU Scientific Library generated values and include Boost comparison statistics, but this file does not call GSL or Boost at runtime.

## Risks and Edge Cases

- The chunk boundary splits `data186`; any chunk merger must join this with the next chunk before treating the file as syntactically complete.
- The `VERIFY` macro used under `__TEST_DEBUG` refers to `max_abs_frac`, so it is only valid inside the later test helper's scope. Using it elsewhere would fail to compile in debug mode.
- The final field in each testcase is always `0.0` in this chunk. It is part of the shared testcase struct but appears unused by the later comparison pattern, so automated transformations should preserve it rather than infer it is dead.
- The tolerance is intentionally many orders of magnitude larger than the recorded reference error. This makes the test robust to implementation variation but can hide smaller numerical regressions.
- The table includes singularity-adjacent behavior at `phi=pi/2`, high `nu`, and large `|k|`; those rows tend to have the largest expected values and should be preserved exactly.

## Unresolved Cross-Chunk References

- The completion of `data186`, its `toler186`, additional datasets `data187` onward, the templated `test` function, and `main` are outside this chunk.
- The exact invocation order of `test(dataNNN, tolerNNN)` is not visible here, though the naming strongly implies one call per dataset in numeric order.
- Whether the unused final testcase field is read anywhere cannot be fully proven from this chunk alone; visible later context is needed for the helper body and all call sites.


### chunk_1ad9449c4ee5_0002 lines 5984-6341

# Chunk Research: chunk_1ad9449c4ee5_0002

Source path: `sources/gcc/libstdc++-v3/testsuite/special_functions/13_ellint_3/check_value.cc`
Line range: 5984-6341

## Scope

This chunk covers the final tail of the `data186` fixture, all fixture arrays `data187` through `data190`, their tolerance constants, the shared `test` template, and the complete `main()` call list that dispatches all `data001` through `data190` datasets. It is the closing executable portion of the `ellint_3` value-checking test.

## APIs and Types

- `testcase_ellint_3<double>` is the fixture element type for the datasets in this chunk. From `specfun_testcase.h`, its fields are `f0`, `k`, `nu`, `phi`, and `f`; this chunk uses `f0`, `k`, `nu`, and `phi` during validation while the trailing `f` field is always initialized as `0.0` and not read here.
- `data187`, `data188`, `data189`, and `data190` are `const testcase_ellint_3<double>[10]` arrays for `k = 0.90000000000000013` and `nu` values `0.60000000000000009`, `0.70000000000000007`, `0.80000000000000004`, and `0.90000000000000002`.
- The visible tail of `data186` belongs to the preceding fixture for `k = 0.90000000000000013`, `nu = 0.50000000000000000`; the chunk includes entries for larger `phi` values plus `toler186`.
- `toler186` through `toler190` are all `const double` with value `2.5000000000000020e-13`.
- `template<typename Ret, unsigned int Num> void test(const testcase_ellint_3<Ret> (&data)[Num], Ret toler)` is the only local function template defined in this chunk. It infers `Num` from the array reference and validates each datum against `std::ellint_3`.
- `int main()` is the file entry point and calls `test(dataNNN, tolerNNN)` for every dataset `001` through `190`, then returns `0`.

## Control Flow

- The dataset declarations are static initialization only. There is no runtime control flow in the data blocks themselves.
- `test` computes `eps = std::numeric_limits<Ret>::epsilon()`, initializes `max_abs_diff` and `max_abs_frac` to `-Ret(1)`, then iterates over all `Num` entries.
- For each fixture entry, `test` calls `std::ellint_3(data[i].k, data[i].nu, data[i].phi)`, compares the result with `data[i].f0`, and updates `max_abs_diff` when the absolute difference grows.
- Fractional error is only considered when both `f0` and computed `f` are greater than `10 * eps` in absolute value. This skips near-zero entries such as the `phi = 0` datum, where relative error would be unstable.
- The only assertion is `VERIFY(max_abs_frac < toler)`. `max_abs_diff` is computed but not asserted in the non-debug path; it is useful only for tracking/debug output conventions.
- `main` performs a flat, explicit sequence of `190` calls. In this chunk, the list starts at `data001` and ends at `data190`; the last five calls validate `data186` through `data190`, including all datasets visible in this line range.

## State and Data

- The fixtures in this chunk continue the file's grid of elliptic integral test values. The sampled `phi` values are the standard ten-point sequence from `0` through `pi/2` in roughly ten-degree increments.
- The expected result `f0` increases monotonically with `phi` for each visible dataset. For fixed `k = 0.90000000000000013`, the final `phi = pi/2` values also increase as `nu` increases: `data187` ends at about `3.955`, `data188` at `4.699`, `data189` at `5.982`, and `data190` at `8.994`.
- The comment statistics above each fixture describe comparison against Boost-generated reference values, including max absolute difference, max relative difference, mean difference, variance, and standard deviation. The file header says the broader test compares against values generated by GSL, so the comments and provenance should be reconciled with earlier generation history before changing reference data.
- No mutable global state is introduced. Runtime state is local to `test`: `eps`, `max_abs_diff`, `max_abs_frac`, `num_datum`, loop index, computed `f`, expected `f0`, and `diff`.

## Dependencies

- C++ standard library dependencies visible from the file context are `<limits>` for `std::numeric_limits`, `<cmath>` for `std::ellint_3` and `std::abs`, and the C++11 special math function enable macro passed by the DejaGnu directive.
- `VERIFY` comes from `<testsuite_hooks.h>` in normal builds and aborts on assertion failure. Under `__TEST_DEBUG`, the local debug macro only prints failure information and does not abort, changing failure behavior intentionally for diagnostics.
- `testcase_ellint_3` comes from `<specfun_testcase.h>`.
- The file has DejaGnu directives requiring a C++11 run test and `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`, which is needed for exposing the special math functions in this libstdc++ test mode.
- `main` depends on every earlier `data001` through `data185` and `toler001` through `toler185` declaration from previous chunks, plus the `data186` declaration that starts before this chunk.

## Risks

- The chunk starts in the middle of `data186`; any isolated rewrite of this span could corrupt that fixture because its declaration and first entries are outside the chunk.
- `test` asserts only the maximum fractional error. Absolute error is tracked but not used for pass/fail, so cases with small expected values are effectively skipped by the relative-error guard rather than checked by an absolute tolerance.
- `max_abs_frac` starts at `-1`; if every datum were skipped by the near-zero guard, the assertion would pass. The current datasets contain nonzero values, but this template behavior matters if future datasets are added.
- The manually enumerated `main` list is easy to desynchronize from fixture declarations. Missing one `test(dataNNN, tolerNNN)` call would silently leave a fixture unused.
- All visible tolerances are identical and much looser than the comment-reported relative errors. This is typical for portable libm testing but means the comments are not enforcement thresholds.
- `std::ellint_3` is called with argument order `(k, nu, phi)`. Any implementation or wrapper assuming the mathematical notation order `(nu, k, phi)` would produce invalid comparisons.

## Unresolved Cross-Chunk References

- `data186` is only partially visible here; its declaration, metadata comments, and first seven entries are in the previous chunk.
- `data001` through `data185` and `toler001` through `toler185` are referenced by `main` but defined before this chunk.
- The file-level includes, DejaGnu directives, debug `VERIFY` macro branch, and comments describing value provenance are outside the requested line range.
- The actual implementation of `std::ellint_3` is not in this test file; this chunk only exercises the exported standard-library API.

