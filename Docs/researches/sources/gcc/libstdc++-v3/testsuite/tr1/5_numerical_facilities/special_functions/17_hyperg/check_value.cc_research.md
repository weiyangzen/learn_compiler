# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/17_hyperg/check_value.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ccc912fb4d63_0001: lines 1-4971
- chunk_9afe73e1fd01_0002: lines 4972-9921
- chunk_57a9cd8c66c7_0003: lines 9922-12567

## Synthesized Findings

### chunk_ccc912fb4d63_0001 lines 1-4971

# Chunk Research: chunk_ccc912fb4d63_0001

Source path: `sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/17_hyperg/check_value.cc`  
Line range: 1-4971

## Scope And Role

This chunk is the opening 4,971 lines of a libstdc++ TR1 special-functions testsuite source for `std::tr1::hyperg`, the Gauss hypergeometric function. The file is generated-style numeric conformance data: it records expected double-precision values produced from GNU Scientific Library comparisons and later feeds those tables into a common verification harness.

The visible range contains the DejaGnu test directives, includes, optional debug `VERIFY` definition, and almost all of the first 99 `testcase_hyperg<double>` data arrays. Complete fixtures in this chunk are `data001` through `data098`, each with 19 samples and a matching `tolerNNN` constant. The chunk ends inside the initializer for `data099`, so `data099`, its tolerance, the `test` template, and `main` are cross-chunk material.

## APIs

The chunk does not define ordinary callable APIs in the production-library sense. It contributes file-scope test data and configuration consumed by code later in the same source file:

- DejaGnu directives at lines 1-3:
  - `dg-do run { target c++11 }` makes this a runtime test requiring C++11.
  - `dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__ -ffp-contract=off"` enables C++ special math declarations and disables floating-point contraction for reproducibility.
  - `dg-additional-options "-ffloat-store" { target { m68*-*-* || ia32 } }` adds extra precision-control behavior on targets susceptible to excess FP precision.
- Includes at lines 25-39:
  - `<limits>` and `<tr1/cmath>` for numeric limits and `std::tr1::hyperg`.
  - `<iostream>` only under `__TEST_DEBUG`, where this chunk defines a local diagnostic `VERIFY(A)` macro.
  - `<testsuite_hooks.h>` otherwise, which supplies the normal libstdc++ testsuite `VERIFY`.
  - `<specfun_testcase.h>`, which defines `testcase_hyperg<T>` with fields `f0`, `a`, `b`, `c`, `x`, and `f`.
- Data arrays:
  - `data001` through `data098` are complete `const testcase_hyperg<double>[19]` arrays.
  - `data099` begins at line 4948 and is incomplete at line 4971.
  - Each initializer entry is ordered as `{ f0, a, b, c, x, f }`, where `f0` is the reference result, `a`, `b`, `c`, and `x` are the hypergeometric inputs, and the final `f` field is always `0.0` in this chunk.
- Tolerances:
  - `toler001` through `toler098` are all `2.5000000000000020e-13`.
  - No tolerance for `data099` is visible before the chunk boundary.

## Data Coverage

The completed fixtures cover a structured grid of parameters over 19 `x` samples from approximately `-0.9` through `0.9` in steps of `0.1`. The visible grid is ordered lexicographically by `a`, then `b`, then `c`:

- `a = 0.0`: complete combinations for `b` in `{0.0, 0.5, 1.0, 2.0, 5.0, 10.0, 20.0}` and `c` in `{2.0, 4.0, 6.0, 8.0, 10.0}` (`data001`-`data035`).
- `a = 0.5`: the same `b` and `c` grid (`data036`-`data070`).
- `a = 1.0`: complete combinations for `b` in `{0.0, 0.5, 1.0, 2.0, 5.0}` and `c` in `{2.0, 4.0, 6.0, 8.0, 10.0}` (`data071`-`data095`), plus `b = 10.0` for `c = 2.0, 4.0, 6.0` (`data096`-`data098`).
- The chunk starts `data099` for `a = 1.0`, `b = 10.0`, `c = 8.0`; only entries through `x = 0.1` are visible in this range.

Many early arrays with `a == 0.0` or `b == 0.0` have constant expected value `1.0`, reflecting the terminating/trivial hypergeometric cases. Later arrays show rising values as positive `x` approaches `0.9`, especially for larger positive parameters.

## Control Flow

There is no runtime control flow in the data bodies themselves. The only control logic visible in this chunk is compile-time conditional setup:

- `__TEST_DEBUG` selects a local `VERIFY(A)` macro that prints the source line and `max_abs_frac` to `std::cout` instead of using the normal testsuite hook.
- Without `__TEST_DEBUG`, `<testsuite_hooks.h>` supplies the assertion behavior.
- The DejaGnu directives influence how the test driver compiles and runs the file but are comments from the C++ compiler's perspective.

The actual runtime loop that calls `std::tr1::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)`, compares against `data[i].f0`, tracks maximum absolute and fractional error, and applies `VERIFY(max_abs_frac < toler)` is outside this chunk.

## State

State in this range is immutable file-scope test state:

- `const testcase_hyperg<double>` arrays hold reference values and parameters.
- `const double tolerNNN` values hold the maximum allowed fractional error for completed arrays.
- The debug `VERIFY` macro, when enabled, assumes a variable named `max_abs_frac` exists in the scope where the macro is invoked; that variable is not declared in this chunk but is part of the later test helper.

There are no mutable globals, no local variables in executable code, no allocation, no I/O except the debug macro body, and no side effects from the data declarations themselves.

## Dependencies

The chunk depends on several external testsuite and library pieces:

- `std::tr1::hyperg` is declared by `<tr1/cmath>` only when special math declarations are requested through `__STDCPP_WANT_MATH_SPEC_FUNCS__`.
- `testcase_hyperg<T>` comes from `sources/gcc/libstdc++-v3/testsuite/util/specfun_testcase.h`; its field order is essential because all fixture rows use aggregate initialization.
- Normal assertion behavior comes from libstdc++'s `<testsuite_hooks.h>`.
- The generated reference values are documented as being compared against GSL, but GSL is not a build-time or runtime dependency of this test source.
- Later same-file code must see every `dataNNN` and `tolerNNN` symbol when it issues `test(dataNNN, tolerNNN)` calls.

## Risks And Edge Cases

- The fixture rows rely on aggregate field order. Any change to `testcase_hyperg` layout would silently reinterpret constants.
- `-ffp-contract=off` and target-specific `-ffloat-store` are part of the numeric reproducibility contract. Removing them may change last-bit behavior and cause fragile tolerance failures on some targets.
- All completed tolerances in this chunk are tight (`2.5e-13`), so changes in `std::tr1::hyperg` algorithms, overload resolution, excess precision, or libm behavior can surface as test failures.
- The test harness later verifies maximum fractional error only when both expected and observed values exceed `10 * epsilon`; this makes zero or near-zero cases less directly constrained by the visible tolerance constants.
- Several arrays exercise rapidly growing values near `x = 0.9`; these are sensitive to overflow, cancellation, and algorithmic branch choices in the hypergeometric implementation.
- The final `f` field in each row is unused by the visible chunk and appears to be a placeholder inherited from the testcase struct shape. Readers should not mistake it for the observed function value.
- This chunk is not a syntactically complete C++ translation unit by itself because it ends inside `data099`.

## Unresolved Cross-Chunk References

- `data099` is opened in this chunk but completed after line 4971, along with its `toler099`.
- The later `test` template defines the runtime comparison semantics, including use of `std::numeric_limits`, `std::abs`, `std::tr1::hyperg`, and `VERIFY`.
- `main` later calls `test(data001, toler001)` and continues through all data arrays in the full file; only the first 98 data/tolerance pairs are complete in this range.
- Arrays beyond `data099`, including remaining combinations for larger `a`, `b`, and `c`, are outside this chunk and are needed for the full file's coverage story.
- The full file-level report should merge this chunk with later chunks before making claims about total number of fixtures, all tolerance values, or complete parameter coverage.


### chunk_9afe73e1fd01_0002 lines 4972-9921

# Chunk Research: chunk_9afe73e1fd01_0002

Source path: `sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/17_hyperg/check_value.cc`
Line range: 4972-9921

## Scope

This chunk is a middle slice of the generated TR1 hypergeometric-function conformance test data. It contains no executable control logic of its own. Instead, it contributes `const testcase_hyperg<double>` arrays and matching `const double tolerNNN` tolerance constants that are consumed by the shared `test(...)` harness and `main()` later in the file.

The requested range starts inside the existing `data099` table, then contains complete fixture groups `data100` through `data197`, and ends inside the beginning of `data198`. Every complete group follows the same layout: a GSL comparison statistics comment, a 19-element table over `x` values from approximately `-0.9` through `0.9`, and a tolerance constant used for the relative-error assertion.

## APIs And Entry Points

- `data099[19]` and `toler099`: this chunk includes only the final positive-`x` entries of `data099` plus its tolerance. The table declaration and GSL statistics header are in the previous chunk.
- `data100[19]` through `data197[19]`: complete fixture arrays in this range. Each array element is a `testcase_hyperg<double>` initializer with fields matching the surrounding file's convention: expected value `f0`, parameters `a`, `b`, `c`, input `x`, and trailing unused/error slot `0.0`.
- `toler100` through `toler197`: tolerance constants paired with the complete tables in this chunk. All are `2.5000000000000020e-13` except `toler136`, which is `5.0000000000000039e-13`, and `toler161`, which is `2.5000000000000015e-12`.
- `data198[19]`: the chunk begins this table and includes entries through the `x=0.1` row at line 9921. The remaining entries and `toler198` are outside the requested range.

The arrays and tolerance symbols are file-scope constants, not functions. Their external behavioral role is established by later calls of the form `test(dataNNN, tolerNNN)` in `main()`.

## Fixture Coverage

The complete fixture groups in this chunk cover these parameter regions for `std::tr1::hyperg(a, b, c, x)`:

- `a=1`: tail of `b=10,c=8` in `data099`; complete `b=10,c=10` in `data100`; complete `b=20,c=2,4,6,8,10` in `data101`-`data105`.
- `a=2`: complete grid for `b=0,0.5,1,2,5,10,20` and `c=2,4,6,8,10` in `data106`-`data140`.
- `a=5`: complete grid for `b=0,0.5,1,2,5,10,20` and `c=2,4,6,8,10` in `data141`-`data175`.
- `a=10`: complete grid for `b=0,0.5,1,2` and `c=2,4,6,8,10` in `data176`-`data195`; complete `b=5,c=2,4` in `data196`-`data197`; start of `b=5,c=6` in `data198`.

The fixture comments report each table's absolute and relative deviation from GNU Scientific Library reference values. For the complete groups in this range, many maximum relative errors are around `1e-15`, while zero-`b` rows are exact identity cases with zero reported deviation. Some high-growth positive-`x` cases have large absolute deviations but small relative deviations, for example `a=5,b=20,c=2` and `a=2,b=20,c=2`, because expected values grow very quickly near `x=0.9`.

## Control Flow

There is no branching or runtime loop in this chunk. Runtime flow is indirect:

1. The translation unit initializes these file-scope constant arrays and tolerances.
2. Later `main()` calls `test(data099, toler099)` through `test(data198, toler198)` and beyond.
3. The shared `test` template iterates over each 19-element array, calls `std::tr1::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)`, computes absolute and relative differences from `data[i].f0`, and verifies `max_abs_frac < toler`.

Within this chunk, the only "flow" is the ordered progression of generated datasets through a parameter grid. The `x` values inside each full table are monotonic from negative to positive, using the same 19-point sweep. Each table has exactly one tolerance constant immediately after its initializer list.

## State And Data

- The chunk defines immutable file-scope data only. There is no mutable state, no static local state, and no side effect.
- Each complete table has 19 rows and is strongly tied to `testcase_hyperg<double>` from `specfun_testcase.h`.
- The data encodes reference values generated against GSL, as stated in the file prologue and in each table's comment block.
- The test state affected at runtime is outside this chunk: `test(...)` uses the table's `f0`, `a`, `b`, `c`, and `x` values to update local `max_abs_diff` and `max_abs_frac`, then `VERIFY`s the tolerance comparison.
- The tolerance constants are deliberately much looser than the comment-reported relative errors. They are regression thresholds for libstdc++'s implementation rather than exact copies of the GSL residuals.

## Dependencies

This chunk depends on definitions and harness code outside the requested line range:

- `testcase_hyperg<double>` is declared by the included `specfun_testcase.h` and determines the field order used by all initializer rows.
- The executable API under test is `std::tr1::hyperg`, made visible by `<tr1/cmath>` and enabled by the DejaGnu option `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`.
- `std::numeric_limits`, `std::abs`, and `VERIFY` are used by the later `test` template, not in this chunk directly.
- The reference data depends on GSL-generated expected values; the file comments state the comparison source, but GSL is not linked or called by this test at runtime.
- DejaGnu directives at the file top select C++11, disable floating-point contraction, and add `-ffloat-store` on selected targets. Those directives affect how this fixture data is compiled and evaluated.

## Risks And Edge Cases

- The chunk boundaries split two arrays. `data099` is incomplete at the start of the range, and `data198` is incomplete at the end. Any per-file merger must stitch those with adjacent chunk reports before treating dataset counts as complete.
- The highest-growth cases near `x=0.9` have very large expected values and sometimes large absolute GSL residuals. The harness asserts relative error only when both actual and expected values are materially above epsilon, so these tables mainly stress relative accuracy and overflow/rounding behavior.
- `b=0` tables are identity cases where the hypergeometric value is exactly `1` across the sweep. They are useful sentinel fixtures but provide limited coverage of the nontrivial series/evaluation paths.
- Tolerances are keyed by symbol name rather than embedded in the arrays. A mismatch between `dataNNN` and `tolerNNN` in later `main()` calls would silently change the effective threshold for that fixture.
- The data is dense generated numeric code. Manual edits risk preserving syntax while corrupting a parameter, expected value, or tolerance; table comments provide only aggregate checks and do not independently validate every row.
- The test's relative-error gate ignores rows where either `f0` or computed `f` is close to zero. That behavior is outside this chunk but relevant to interpreting fixtures with small negative-`x` values.

## Unresolved Cross-Chunk References

- The beginning of `data099`, including its GSL statistics comment and negative/zero `x` rows, is before line 4972.
- The end of `data198`, its closing brace, `toler198`, and subsequent `data199` onward are after line 9921.
- The file prologue, includes, `VERIFY` definition, and `testcase_hyperg` include are outside this chunk.
- The `test` template and `main()` calls that actually consume `data099` through `data198` are later in the file, around lines 12291-12518.
- The implementation of `std::tr1::hyperg` is in libstdc++ special-function code outside this test file; this chunk only supplies expected values for that API.


### chunk_57a9cd8c66c7_0003 lines 9922-12567

# Chunk Research: chunk_57a9cd8c66c7_0003

Source path: `sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/17_hyperg/check_value.cc`

Line range: 9922-12567

## Scope

This chunk covers the tail of the `data198` hypergeometric test table, all complete test tables `data199` through `data245`, the shared `test` template, and the full `main` driver. The file is a generated-looking libstdc++ testsuite program for `std::tr1::hyperg`, comparing implementation results against reference values generated by GSL.

The chunk begins inside an already-open array initializer. Lines 9922-9939 are the final eight entries of `data198` plus `toler198`; the declaration header and first eleven entries for `data198` are outside this chunk.

## APIs And Data Contracts

The main local API is:

```c++
template<typename Ret, unsigned int Num>
void test(const testcase_hyperg<Ret> (&data)[Num], Ret toler)
```

`test` accepts a fixed-size array by reference, preserving `Num` at compile time, and a relative-error tolerance. It is instantiated by `main` for `testcase_hyperg<double>[19]` arrays and `double` tolerances.

The chunk depends on `testcase_hyperg<T>` from `specfun_testcase.h`, whose fields are visible from usage and external definition as:

```c++
{ f0, a, b, c, x, f }
```

Only `f0`, `a`, `b`, `c`, and `x` are used by `test`; the final `f` field is always initialized as `0.0` in this chunk and is not read.

The tested library API is `std::tr1::hyperg(a, b, c, x)`, called once per datum. The surrounding file-level dependencies, declared outside the chunk, are `<limits>`, `<tr1/cmath>`, `std::abs`, `VERIFY`, and `specfun_testcase.h`.

## Test Data Covered

All arrays in this region are global `const testcase_hyperg<double>` tables with 19 entries, conventionally corresponding to `x` values from `-0.9` through `0.9` in steps of `0.1`. Each table has comments summarizing GSL comparison statistics: maximum absolute difference, maximum relative difference, mean difference, variance, and standard deviation.

Data groups in the chunk:

- `data198` tail: `a=10`, `b=5`, `c=6`; only entries for positive `x` starting at approximately `0.2` are in this chunk; `toler198 = 2.5000000000000020e-13`.
- `data199`-`data200`: `a=10`, `b=5`, `c in {8,10}`; tolerance `2.5e-13`.
- `data201`-`data205`: `a=10`, `b=10`, `c in {2,4,6,8,10}`; tolerance `2.5e-13`.
- `data206`-`data210`: `a=10`, `b=20`, `c in {2,4,6,8,10}`; `data210` uses the looser `5.0000000000000039e-13`, others use `2.5e-13`.
- `data211`-`data215`: `a=20`, `b=0`, `c in {2,4,6,8,10}`; tolerance `2.5e-13`.
- `data216`-`data220`: `a=20`, `b=0.5`, `c in {2,4,6,8,10}`; tolerance `2.5e-13`.
- `data221`-`data225`: `a=20`, `b=1`, `c in {2,4,6,8,10}`; tolerance `2.5e-13`.
- `data226`-`data230`: `a=20`, `b=2`, `c in {2,4,6,8,10}`; `data226` uses `5.0000000000000039e-13`, others use `2.5e-13`.
- `data231`-`data235`: `a=20`, `b=5`, `c in {2,4,6,8,10}`; tolerance `2.5e-13`.
- `data236`-`data240`: `a=20`, `b=10`, `c in {2,4,6,8,10}`; `data240` uses `5.0000000000000039e-13`, others use `2.5e-13`.
- `data241`-`data245`: `a=20`, `b=20`, `c in {2,4,6,8,10}`; tolerance `2.5e-13`.

Several high-parameter/high-positive-`x` cases produce very large finite expected values, including magnitudes around `1e+32`, `1e+35`, `1e+38`, `1e+42`, and `1e+46`. These are intentional stress cases for growth near `x = 0.9`.

## Control Flow

The data declarations have no runtime control flow. Runtime behavior starts in `main` at line 12319.

`main` calls `test(dataNNN, tolerNNN)` sequentially for every table from `data001` through `data245`. Within the requested line range, all calls are visible, but many referenced tables and tolerances are declared in earlier chunks. The calls for chunk-local tables begin at `test(data198, toler198)` and continue through `test(data245, toler245)`.

Inside `test`:

1. Compute machine epsilon for `Ret` with `std::numeric_limits<Ret>::epsilon()`.
2. Initialize `max_abs_diff` and `max_abs_frac` to `-1`.
3. Iterate `i` from `0` to `Num - 1`.
4. Evaluate `std::tr1::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)`.
5. Compare the result with `data[i].f0`.
6. Track maximum absolute difference in `max_abs_diff`.
7. If both expected and actual values are larger than `10 * eps` in magnitude, compute `frac = diff / f0` and track `max_abs_frac`.
8. Assert `max_abs_frac < toler` via `VERIFY`.

`max_abs_diff` is calculated but not asserted; the pass/fail criterion is only the maximum relative fraction for non-negligible values.

## State And Mutability

The chunk defines file-scope immutable test data and tolerance constants. There is no dynamic allocation, shared mutable global state, or persistent state across test calls.

Mutable state is local to `test`: `max_abs_diff`, `max_abs_frac`, `num_datum`, loop index `i`, computed `f`, expected `f0`, `diff`, and conditional `frac`.

`main` is deterministic: it runs the full list of tests in declaration order and returns `0` if no `VERIFY` assertion aborts/fails under the active testsuite configuration.

## Dependencies

Chunk-local code depends on definitions and includes outside the line range:

- `testcase_hyperg` from `sources/gcc/libstdc++-v3/testsuite/util/specfun_testcase.h`.
- `std::tr1::hyperg` and `std::abs` from `<tr1/cmath>`.
- `std::numeric_limits` from `<limits>`.
- `VERIFY` from either `<testsuite_hooks.h>` or the local `__TEST_DEBUG` macro branch near the top of the file.
- DejaGnu directives outside this chunk require C++11, define `__STDCPP_WANT_MATH_SPEC_FUNCS__`, disable FP contraction, and add `-ffloat-store` on selected targets.
- The reference values are documented as generated by GNU Scientific Library, but GSL is not linked or called by this test at runtime.

## Risks And Edge Cases

- The chunk boundary starts in the middle of `data198`; interpreting or moving only this chunk without prior lines would leave invalid C++ syntax and an incomplete test table.
- Some expected values are extremely large but still finite in `double`. Small implementation or platform differences near `x=0.9` can become large absolute differences while still passing relative tolerance.
- The relative check skips points where either `f0` or computed `f` is at most `10 * epsilon` in absolute value. This avoids unstable relative division near zero but may hide absolute-error regressions for near-zero cases.
- `max_abs_diff` is dead for pass/fail purposes. It is useful only for debugging if inspected manually, not by the assertion.
- `max_abs_frac` starts at `-1`; if every datum in a table were skipped by the near-zero guard, `VERIFY(max_abs_frac < toler)` would pass. The visible tables generally include nonzero values, especially `x=0` with expected `1`, so this is not an immediate issue for these data sets.
- Under `__TEST_DEBUG`, the local `VERIFY` macro shown outside the chunk only prints failure details and does not appear to abort, which changes failure behavior compared with the normal testsuite hook.
- The tolerances are tight (`2.5e-13` or `5.0e-13`) and could be sensitive to library algorithm changes, compiler floating-point options, or target-specific floating-point behavior.

## Unresolved Cross-Chunk References

- `data198` declaration header and entries for `x=-0.9` through `x=0.1` are before line 9922.
- `data001` through `data197` and `toler001` through `toler197` are referenced by `main` but declared in earlier chunks.
- The file prologue, testsuite directives, includes, and `VERIFY` definition are outside this chunk.
- The exact definition of `testcase_hyperg` is in `specfun_testcase.h`, not in this source chunk.
- Any generator that produced these GSL reference tables is not present in this chunk.

