# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_value.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ce13f96bd7e5_0001: lines 1-4971
- chunk_7d52ed359468_0002: lines 4972-9921
- chunk_769ada1551a3_0003: lines 9922-12568

## Synthesized Findings

### chunk_ce13f96bd7e5_0001 lines 1-4971

# Chunk Research: chunk_ce13f96bd7e5_0001

Source path: `sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_value.cc`
Line range: 1-4971

## Scope And Purpose

This chunk is the opening portion of a libstdc++ testsuite runtime test for `__gnu_cxx::hyperg`, the Gauss hypergeometric special function. It contains DejaGnu directives, license/test metadata, includes, conditional debug support, and the first large block of generated reference data. The reference values are documented as generated against the GNU Scientific Library.

The visible data tables cover `testcase_hyperg<double>` cases over `x` values from approximately `-0.9` through `0.9` in increments of `0.1`. Each row has the shape defined by `testsuite/util/specfun_testcase.h`: expected value `f0`, parameters `a`, `b`, `c`, input `x`, and placeholder/computed field `f`.

## APIs And Declarations

- Test directives at the top request a C++11 run test, define `__STDCPP_WANT_MATH_SPEC_FUNCS__`, disable floating point contraction, add `-ffloat-store` on selected m68k/ia32 targets, and skip strict dialect modes where extensions are not available.
- Included headers in this chunk are `<limits>`, `<cmath>`, `<testsuite_hooks.h>` or `<iostream>` under `__TEST_DEBUG`, and `<specfun_testcase.h>`.
- `VERIFY(A)` is conditionally defined only when `__TEST_DEBUG` is set. In debug mode it prints the source line and `max_abs_frac`; otherwise it is expected to come from `testsuite_hooks.h`.
- The chunk defines many file-scope `const testcase_hyperg<double> dataNNN[19]` arrays and matching `const double tolerNNN` tolerance constants.
- No callable test function is defined in this chunk. The later file-level harness consumes these arrays through `test(dataNNN, tolerNNN)` calls.

## Data Coverage In This Chunk

Complete tables visible in this range:

- `data001` through `data098`, each with 19 rows and a matching `toler001` through `toler098`.
- All complete tolerances in this chunk are `2.5000000000000020e-13`.
- For all complete tables, the `x` grid is the same 19-point sweep from negative to positive values, centered at `0.0`.
- Parameter grid fully covered by complete tables:
  - `a = 0.0` with `b = 0.0, 0.5, 1.0, 2.0, 5.0, 10.0, 20.0` and `c = 2.0, 4.0, 6.0, 8.0, 10.0`.
  - `a = 0.5` with the same `b` and `c` grid.
  - `a = 1.0` with `b = 0.0, 0.5, 1.0, 2.0, 5.0` across all listed `c` values, plus `b = 10.0` for `c = 2.0, 4.0, 6.0`.

Partial table visible at the chunk boundary:

- `data099` starts at line 4948 for `a = 1.0`, `b = 10.0`, `c = 8.0`.
- Lines 4951-4971 include only the first 11 visible rows, ending mid-initializer after the expected value for the `x = 0.1...` row. The array closing brace and `toler099` are outside this chunk.

## Control Flow

There is no runtime loop or function body in this line range. The effective control flow is declarative initialization:

1. DejaGnu configures how the test is compiled and run.
2. The translation unit includes the special-function testcase POD definition and test verification support.
3. File-scope constant arrays are initialized before `main`.
4. Later chunks define the `test` template and `main`, which iterate over each array, call `__gnu_cxx::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)`, compare against `data[i].f0`, track maximum absolute and fractional differences, and apply `VERIFY(max_abs_frac < toler)`.

Because this chunk has only data declarations, its behavioral role is to feed the later harness rather than to branch or mutate state itself.

## State And Data Model

- All visible state is immutable file-scope `const` data.
- Each data set is keyed by the `dataNNN` numeric suffix and paired with the same-suffix tolerance constant.
- Each `testcase_hyperg<double>` row stores:
  - `f0`: expected GSL reference value.
  - `a`, `b`, `c`: hypergeometric parameters.
  - `x`: evaluation point.
  - `f`: always initialized as `0.0` in this chunk and not visibly used here.
- For cases where `a == 0.0` or `b == 0.0`, the expected value is consistently `1.0`, matching the terminating/identity behavior of the hypergeometric series.
- For larger positive parameters and positive `x`, expected values can grow quickly, especially near `x = 0.9`; these are still represented as finite `double` constants in this chunk.

## Dependencies

- `testcase_hyperg` comes from `sources/gcc/libstdc++-v3/testsuite/util/specfun_testcase.h`.
- `VERIFY` comes from `testsuite_hooks.h` unless `__TEST_DEBUG` locally redefines it.
- The runtime function under test, `__gnu_cxx::hyperg`, is not called in this chunk but is the consumer-side dependency in the later harness.
- The generated constants depend on GNU Scientific Library reference output, according to file comments.
- The compile behavior depends on libstdc++ testsuite/DejaGnu handling of `{ dg-* }` directives and target selectors.

## Risks And Edge Cases

- The chunk ends inside `data099`; any per-file merge must join this chunk with the next one before treating the C++ initializer as complete.
- The data arrays are manually or generated-source indexed by suffix. Any insertion/deletion can desynchronize `dataNNN`, `tolerNNN`, and later `main()` calls.
- Tight uniform tolerance (`2.5e-13`) means platform floating point behavior matters. The top directives already compensate partly with `-ffp-contract=off` and target-specific `-ffloat-store`.
- Debug mode `VERIFY` references `max_abs_frac`, which is not declared in this chunk. It only makes sense inside the later `test` function body.
- These are extension tests; strict dialect modes are explicitly skipped, so moving this source into a different test category could change expectations.
- The final field in each testcase row is always `0.0`; if future harness code starts reading `data[i].f`, these tables would not provide computed results there.

## Unresolved Cross-Chunk References

- Completion of `data099` and declaration of `toler099` are outside this chunk.
- Tables `data100` through `data245` are outside this chunk.
- The `test` template and `main()` are outside this chunk; they define the actual comparison algorithm and enumerate all table/tolerance pairs.
- The chunk refers indirectly to `__gnu_cxx::hyperg`, but the include or declaration path that makes it available is not visible here beyond the special math feature macro and included headers.


### chunk_7d52ed359468_0002 lines 4972-9921

# Chunk Research: chunk_7d52ed359468_0002

Source path: `sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_value.cc`
Line range: 4972-9921

## Scope

This chunk is the middle of a generated-style libstdc++ testsuite source for the Gauss hypergeometric function test named `hyperg`. It contains global constant reference data and tolerances, not the executable harness itself. The visible data compare `__gnu_cxx::hyperg(a, b, c, x)` against values generated by GNU Scientific Library, with one fixed 19-point `x` sweep per parameter tuple.

The range starts inside the `data099` initializer and ends inside the `data198` initializer. Fully visible arrays run from `data100` through `data197`. The visible tolerances run from `toler099` through `toler197`.

## APIs And Data Surfaces

- `const testcase_hyperg<double> dataNNN[19]` arrays define test cases for the shared `test` template later in the file. Each row has the shape `{ f0, a, b, c, x, 0.0 }`, where `f0` is the expected value and the last slot is unused padding/error metadata from `testcase_hyperg`.
- `const double tolerNNN` constants define the relative-error threshold passed with the matching `dataNNN` array.
- The arrays depend on the `testcase_hyperg` type from `specfun_testcase.h`, visible in an earlier chunk.
- The runtime API under test, although not called in this chunk, is `__gnu_cxx::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)` from the later shared harness.

Parameter coverage in this chunk:

- Partial tail of `data099`: `a=1`, `b=10`, `c=8`, with the visible portion covering positive `x` values from roughly `0.1` through `0.9`.
- Complete `data100`: `a=1`, `b=10`, `c=10`.
- Complete `data101`-`data105`: `a=1`, `b=20`, `c in {2,4,6,8,10}`.
- Complete `data106`-`data140`: `a=2`, `b in {0,0.5,1,2,5,10,20}`, `c in {2,4,6,8,10}`.
- Complete `data141`-`data175`: `a=5`, `b in {0,0.5,1,2,5,10,20}`, `c in {2,4,6,8,10}`.
- Complete `data176`-`data195`: `a=10`, `b in {0,0.5,1,2}`, `c in {2,4,6,8,10}`.
- Complete `data196`-`data197`: `a=10`, `b=5`, `c in {2,4}`.
- Partial start of `data198`: `a=10`, `b=5`, `c=6`, visible through the first line of the `x=0.1` row.

Most tolerances are `2.5000000000000020e-13`. Two visible complete tolerance constants are relaxed: `toler136 = 5.0000000000000039e-13` for `a=2,b=20,c=2`, and `toler161 = 2.5000000000000015e-12` for `a=5,b=5,c=2`.

## Control Flow

There is no local executable control flow in lines 4972-9921. The code is a sequence of namespace-scope constant declarations consumed by later code:

- `main()` later calls `test(dataNNN, tolerNNN)` for every numbered dataset.
- `test` later loops across all 19 records in each array, computes `__gnu_cxx::hyperg`, tracks maximum absolute and fractional error, and verifies `max_abs_frac < toler`.
- This chunk's declaration order matters because later `main()` refers to each symbol by name, but the arrays do not call each other or branch locally.

The comments preceding each dataset summarize the offline GSL comparison: maximum absolute difference, maximum relative difference, mean difference, variance, and standard deviation. Those comments do not affect execution but are the only local explanation for unusual tolerances or large absolute errors at high positive `x`.

## State And Data Effects

- The chunk adds many global `const` objects with static storage duration. There is no mutable state and no side effect during normal execution beyond static initialization of literal data.
- Each complete dataset has 19 entries, corresponding to `x` values from `-0.9` to `0.9` in increments of `0.1`, including `x=0`, where the expected value is consistently `1.0`.
- Some datasets contain very large expected values for positive `x`, especially near `x=0.9` with larger `b` or smaller `c`. Examples include `data101`, `data102`, `data136`, `data161`, and the `a=10`/`b=5` families. The associated comments show large absolute differences but tiny relative differences.
- Some `a=10,b=5` negative-`x` datasets include small negative expected values before crossing to positive values. The harness uses relative error only when both expected and computed magnitudes exceed `10 * epsilon`.

## Dependencies

- Earlier file directives select C++11, request special math functions with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`, and disable floating-point contraction with `-ffp-contract=off`.
- Earlier includes provide `<limits>`, `<cmath>`, `testsuite_hooks.h` or debug `VERIFY`, and `specfun_testcase.h`.
- The data format depends on the exact member names expected by the later harness: `f0`, `a`, `b`, `c`, and `x`.
- Later lines define the templated `test` function and `main()` calls that give these declarations executable meaning.
- The expected values are generated against GSL, but GSL is not linked or called by this test source; it is only the offline source of constants recorded in the file.

## Risks And Invariants

- The requested chunk is not independently syntactically complete. It begins on the second line of a `data099` row and ends on the first line of a `data198` row.
- Dataset and tolerance numbering must remain synchronized. If a `dataNNN` array is edited without the matching `tolerNNN` or `main()` call later in the file, the test matrix can silently validate the wrong threshold or fail to compile.
- The shape `dataNNN[19]` is an invariant used by the template array-size parameter. Adding or removing rows changes `Num` and the `x` sweep coverage.
- Relative-error validation is sensitive to expected values near zero. Some visible datasets have small or sign-changing expected values for negative `x`; the harness avoids relative checks when either magnitude is too close to machine epsilon.
- Large expected values near `x=0.9` make absolute differences look large while relative errors remain around `1e-15`. These cases depend on preserving the relaxed relative tolerances rather than introducing absolute-error-only checks.
- The repeated decimal constants intentionally encode binary floating-point rounding from the generator. Normalizing or shortening literals may alter borderline comparisons on targets with different floating-point behavior.

## Unresolved Cross-Chunk References

- The beginning of `data099`, its comments, and its first ten records are before line 4972.
- The completion of `data198`, `toler198`, later datasets `data199`-`data245`, the `test` function, and `main()` are after line 9921.
- The definition of `testcase_hyperg` is outside this file range in `specfun_testcase.h`.
- The implementation of `__gnu_cxx::hyperg` is outside this testsuite file, so algorithmic behavior, domain handling, and error propagation are not visible here.
- The origin script or generator that produced the GSL comparison constants is not visible in this chunk.


### chunk_769ada1551a3_0003 lines 9922-12568

# Chunk Research: chunk_769ada1551a3_0003

Source path: `sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_value.cc`
Line range: 9922-12568

## Scope

This chunk is the final segment of a libstdc++ testsuite source file for `__gnu_cxx::hyperg`, the Gauss hypergeometric special function. It contains the tail of generated expected-value fixtures and the complete local execution harness that validates every fixture set in the file.

The chunk begins in the middle of `data198`, then defines `toler198`, complete fixture arrays `data199` through `data245`, their tolerances, the templated `test` function, and `main()`.

## APIs And Data Contracts

- `const testcase_hyperg<double> dataNNN[19]`: each fixture array stores 19 samples. Each row has the expected value `f0`, parameters `a`, `b`, `c`, test point `x`, and a trailing `0.0` field from the `testcase_hyperg` record layout.
- `const double tolerNNN`: per-array maximum relative-error tolerance consumed by `test`.
- `template<typename Ret, unsigned int Num> void test(const testcase_hyperg<Ret> (&data)[Num], Ret toler)`: validates one fixture array by recomputing `__gnu_cxx::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)`.
- `int main()`: runs `test(data001, toler001)` through `test(data245, toler245)` and returns `0` if all `VERIFY` checks pass.

The visible fixture arrays cover high-parameter combinations with `a=10` or `a=20`, `b` in `{0, 0.5, 1, 2, 5, 10, 20}` depending on the block, `c` in `{2, 4, 6, 8, 10}`, and `x` sweeping from `-0.9` to `0.9` in 0.1 increments. The comments above each array record comparison statistics against GSL: maximum absolute error, maximum relative error, mean error, variance, and standard deviation.

Notable local tolerances are mostly `2.5000000000000020e-13`; `data210`, `data226`, and `data240` use `5.0000000000000039e-13`.

## Control Flow

The test harness is simple and linear:

1. `main()` calls `test` once for each numbered fixture/tolerance pair.
2. `test` initializes `eps`, `max_abs_diff`, and `max_abs_frac`.
3. For each datum, it computes `f = __gnu_cxx::hyperg(a, b, c, x)` and compares it with `f0`.
4. It tracks `max_abs_diff` for diagnostics, but the only enforced condition is relative error.
5. Relative error is considered only when both `f0` and `f` have magnitude greater than `10 * epsilon`.
6. `VERIFY(max_abs_frac < toler)` fails the testsuite case if the maximum relative error exceeds the fixture tolerance.

The generated data block has no branching beyond the harness loop. Runtime cost is fixed at 245 arrays times 19 values, so 4655 `hyperg` evaluations for the complete file.

## State

All fixture data and tolerance values are file-scope `const` objects. The harness uses only stack-local variables inside `test`; it does not mutate global state and has no persistent caches or I/O in this chunk.

`max_abs_diff` is computed but not asserted in this non-debug path. It is useful only indirectly if the earlier `VERIFY` macro definition emits diagnostics that reference local variables.

## Dependencies

Visible dependencies from this chunk:

- `testcase_hyperg<Ret>`: record type used for fixture rows; defined outside this chunk via `specfun_testcase.h`.
- `__gnu_cxx::hyperg`: implementation under test, enabled by the file-level special-functions configuration outside this chunk.
- `std::numeric_limits<Ret>::epsilon()` and `std::abs`: standard library facilities included before this chunk.
- `VERIFY`: testsuite assertion macro defined before this chunk, normally from `testsuite_hooks.h`, with an alternate debug definition under `__TEST_DEBUG`.

The fixture comments state that expected values are generated against GSL, but this test source does not call GSL at runtime.

## Risks And Edge Cases

- The line range starts mid-array for `data198`; the array declaration and most of that fixture belong to the preceding chunk, while this chunk contains its final entries and `toler198`.
- Several visible arrays intentionally exercise extremely large values near `x=0.9`, including magnitudes up to around `1e+46`. These stress overflow margins, cancellation, and relative-error behavior in `__gnu_cxx::hyperg`.
- Some arrays have very large absolute differences from the GSL values but tiny relative error. The harness enforces only relative tolerance, so absolute-error regressions for huge values are not independently caught.
- The relative-error update skips samples when either computed or expected magnitude is not greater than `10 * epsilon`. If a computed result becomes `NaN`, the magnitude comparison against `eps` can be false, potentially preventing that datum from updating `max_abs_frac`.
- `max_abs_frac` starts at `-1`; if every datum in an array were skipped by the epsilon guard, the final `VERIFY` would pass. The current visible fixture sets generally include nonzero expected values, but the harness contract relies on at least one comparable datum per array.
- `main()` references `data001` through `data197`, whose definitions are outside this chunk. Any missing or renamed earlier fixture breaks compilation even though the final harness is located here.

## Unresolved Cross-Chunk References

- File prologue, DejaGnu directives, includes, `VERIFY` definition, and `testcase_hyperg` declaration are outside this chunk.
- `data001` through `data197` and `toler001` through `toler197` are outside this chunk but are all consumed by `main()`.
- The start of `data198` is outside this chunk; only its final rows and tolerance are visible here.
- Whole-file research should merge this chunk with earlier fixture chunks to describe the complete parameter grid and ensure every `main()` call has a matching fixture definition.

