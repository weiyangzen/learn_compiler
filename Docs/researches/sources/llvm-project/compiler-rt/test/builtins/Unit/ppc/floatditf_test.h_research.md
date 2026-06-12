# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4f91edcab911_0001: lines 1-4475
- chunk_228a8fe5eb3b_0002: lines 4476-8786
- chunk_341804a6efd5_0003: lines 8787-13027
- chunk_25ccdae7aea4_0004: lines 13028-17233
- chunk_94646f1517e7_0005: lines 17234-21414
- chunk_0eaca1e852ac_0006: lines 21415-25603
- chunk_889ea78fbdf5_0007: lines 25604-29802
- chunk_f243c2393151_0008: lines 29803-34029
- chunk_2fbdf77711d5_0009: lines 34030-38018

## Synthesized Findings

### chunk_4f91edcab911_0001 lines 1-4475

# Chunk Research: chunk_4f91edcab911_0001

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 1-4475

## Scope

This chunk covers the opening portion of a large PowerPC compiler-rt unit-test data header for signed 64-bit integer to IBM double-double `long double` conversion. It defines the shared test-case record type and begins the global `tests[]` initializer. The chunk is entirely declarative: there are no functions, loops, branches, macros, includes, or preprocessor guards in the visible range.

The visible data starts with small positive and negative signed 64-bit inputs around 97, then progresses through generated-looking bit-pattern cases up to values around `0x0000002200000800` / `0xffffffddfffff7ff`, whose expected high-double component is near `+-0x1.1000004008p+37`. The array is still open at line 4475; later chunks must provide the remaining rows, the closing `};`, and the `numTests` definition.

## APIs And Data Contracts

- `struct testCase` is declared at lines 1-5 with three fields:
  - `uint64_t input`: the raw 64-bit test input bit pattern.
  - `double hi`: expected high component of the resulting IBM double-double value.
  - `double lo`: expected low component of the resulting IBM double-double value.
- `struct testCase tests[]` begins at line 7. This is a translation-unit-scope array definition, not a declaration. It has external linkage unless the including source gives it internal linkage indirectly, which it does not.
- Lines 8-4475 contribute 4468 array elements. Each element has the shape `{ INT64_C(<hex64>), <double-hex-literal>, <double-hex-literal> },`.
- In this chunk all `lo` values are exactly `0x0p+0`. Later chunks are needed to determine where, and why, non-zero or negative low components enter the signed conversion test corpus.
- The array depends on the including source having already included `<stdint.h>` or another header that defines `uint64_t` and `INT64_C`. The header itself does not include prerequisites.
- The array depends on C99 hexadecimal floating constants such as `0x1.84p+6` and `-0x1.1000004008p+37`.

The implied consumer contract, visible from nearby files, is a PowerPC-specific test driver that iterates `i = 0 .. numTests - 1`, assigns `expected.hi = tests[i].hi`, `expected.lo = tests[i].lo`, computes `__floatditf(tests[i].input)`, and compares the `DD` high/low double fields against the expected pair. This chunk provides only the early `tests[]` entries needed by that loop.

## Control Flow

There is no runtime control flow in this chunk. Its only behavioral effect is compile-time initialization of a global array.

The control flow that consumes this data is outside the chunk:

- The test driver declares `COMPILER_RT_ABI long double __floatditf(int64_t)`.
- It loops over `numTests`.
- It converts each `tests[i].input` through `__floatditf`.
- It compares the resulting `DD` representation against `tests[i].hi` and `tests[i].lo`.
- It prints and exits on the first mismatch.

Because this header is data-only and the array is contiguous, ordering matters only to diagnostics and coverage grouping; there is no early-exit behavior inside the data itself. A single malformed initializer in this chunk can prevent the full test translation unit from compiling, and a single incorrect expected tuple can fail the runtime test at the matching index.

## State And Invariants

- This chunk introduces global mutable storage through `tests[]`. The test driver treats it as read-only, but the array is not declared `const`.
- `numTests` is not visible here. The full file defines it after the array closes, so this chunk is structurally incomplete on its own.
- The positive and negative entries appear in adjacent pairs for the same or nearby magnitude. Example at lines 8-11:
  - `0x0000000000000061` expects `0x1.84p+6`.
  - `0xffffffffffffff9e` expects `-0x1.88p+6`.
  - `0x0000000000000062` expects `0x1.88p+6`.
  - `0xffffffffffffff9d` expects `-0x1.8cp+6`.
- The negative input rows are represented as two's-complement 64-bit hex patterns stored in a `uint64_t` field. The conversion to the `int64_t` argument type happens at the call site.
- In this chunk, each negative expected `hi` is slightly offset from the positive partner because the paired two's-complement constants represent `-(n + 1)`-style neighbors for many rows, not simply the sign-negation of the previous positive row.
- Every visible expected low component is zero, so these rows primarily test cases where the IBM double-double result is exactly representable in a single double high component.
- The visible exponent range grows from `p+6` to `p+37`. This is still below the highest signed 64-bit cases found later in the file.

## Dependencies

Visible direct dependencies:

- `uint64_t` and `INT64_C` from `<stdint.h>`.
- C99/C11 support for hexadecimal integer and floating constants.
- The PowerPC double-double test support type `DD` is not used in this header, but is required by the consuming `.c` file to interpret `hi` and `lo` as a `long double`.

Visible repository-level dependencies:

- `sources/llvm-project/compiler-rt/lib/builtins/ppc/floatditf.c` implements `long double __floatditf(int64_t)` using `DD`, a split high/low double calculation, and constants `0x1.0p32` and `0x1.0p52`.
- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` is the nearby signed-conversion test driver. It compares `__floatditf` output against a `tests[]` table and `numTests`.
- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/DD.h` supplies the double-double representation used by the driver and implementation.
- Later lines of this same header complete the `tests[]` definition and define `static const int numTests = sizeof(tests) / sizeof(struct testCase);`.

One notable cross-file issue visible during research: the nearby `ppc/floatditf_test.c` currently includes `"floatunditf_test.h"` rather than `"floatditf_test.h"`. That means this header may not be the active data source for the visible signed test driver unless another build path or generated include substitution uses it. The chunk itself cannot resolve whether this is intentional, stale, or a copy/paste defect.

## Risks And Edge Cases

- Header self-sufficiency risk: the chunk has no include guard and no prerequisite includes. It must be included exactly once in a context that has already provided `uint64_t` and `INT64_C`.
- Linkage risk: `tests[]` is a non-`static` array definition in a header. Multiple inclusion across translation units would create duplicate definitions.
- Signedness risk: `input` is `uint64_t`, but the target function takes `int64_t`. Values above `INT64_MAX` rely on conversion from unsigned 64-bit to signed 64-bit preserving the intended two's-complement bit pattern on the tested platform.
- Constant-type risk: many `INT64_C(0xffff...)` constants are outside the positive signed 64-bit range as written. Their exact type and diagnostics depend on the platform's `<stdint.h>` macro expansion and compiler handling of large hexadecimal constants.
- Completeness risk: this chunk opens `tests[]` but does not close it. Any parser or research consumer must merge with later chunks to see the full initializer, total test count, and whether later rows introduce non-zero low components.
- Coverage interpretation risk: because every visible `lo` is zero, this chunk does not exercise the double-double residual component. It still tests the early integer-to-high-double mapping and signed two's-complement interpretation.
- Diagnostic typo risk outside this chunk: the visible signed test driver prints `"Error on __floatunditf"` even though it calls `__floatditf`. That does not affect execution, but can mislead failure triage.

## Unresolved Cross-Chunk References

- The closing brace and semicolon for `tests[]` are outside lines 1-4475.
- `numTests` is outside this chunk and therefore cannot be validated from this slice alone.
- The full distribution of inputs, including the transition to high exponents near `p+62` and rows with `lo = -0x1p+0`, appears later in the file.
- It is not visible in this chunk whether all generated positive/negative pairings are complete or whether any rows are intentionally asymmetric.
- The active include relationship for `floatditf_test.h` versus `floatunditf_test.h` is unresolved from this chunk. The nearby test driver appears to consume the unsigned header despite calling `__floatditf`.

## Summary

Lines 1-4475 define the record schema and first 4468 initializer rows for a generated PowerPC signed 64-bit-to-double-double conversion test table. The chunk has no executable logic, but it establishes the global `tests[]` state consumed by the test loop. Its main integration hazards are header-level linkage/prerequisite assumptions, reliance on two's-complement signed reinterpretation at the call site, and incompleteness because the array and `numTests` are finalized only in later chunks.


### chunk_228a8fe5eb3b_0002 lines 4476-8786

# Chunk Research: chunk_228a8fe5eb3b_0002

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 4476-8786

## Scope

This chunk is a middle slice of the PowerPC `__floatditf` test-vector header. The visible range is entirely inside the `tests[]` initializer for `struct testCase`, whose fields are `uint64_t input`, `double hi`, and `double lo` as declared earlier in the file.

The chunk contains 4,311 initializer entries. Each entry has the shape `{ INT64_C(<64-bit hex input>), <hex double hi>, 0x0p+0 }`. The first visible entry is line 4476, input `0x0000002200000802`, expected high double `0x1.100000401p+37`; the final visible entry is line 8786, input `0x0000100000408100`, expected high double `0x1.000004081p+44`.

## APIs And Data Defined

- No functions, macros, types, or standalone APIs are defined in this chunk.
- The chunk contributes data rows to the file-level `struct testCase tests[]` array declared before this range.
- Every visible row uses `INT64_C(...)` for the test input, even though the field type is `uint64_t`. In the harness, the value is passed to `__floatditf(int64_t)`, so two's-complement hex constants with high bits set represent negative `int64_t` cases after conversion.
- All visible expected low components are `0x0p+0`. This means these test cases expect the IBM double-double `long double` value to be represented entirely in the high `double` component for the covered integer range.
- The visible high-double exponents are distributed across `p+37`, `p+38`, `p+40`, `p+43`, and `p+44`. Counts in this chunk are: 122 entries at `p+37`, 998 at `p+38`, 1,036 at `p+40`, 1,892 at `p+43`, and 263 at `p+44`.
- There are 2,156 entries with positive high components and 2,155 entries with negative high components. The imbalance is expected from the requested line boundaries: the slice starts and ends on positive entries while most nearby data is organized in positive/negative companion rows.

## Control Flow

There is no local control flow. The chunk is static test data consumed by the PPC-specific `floatditf_test.c` harness.

The consuming flow is external to this range:

1. The harness includes the test-vector header and the `DD.h` double-double helper.
2. It iterates from `i = 0` to `numTests - 1`.
3. For each row, it assigns `expected.hi = tests[i].hi` and `expected.lo = tests[i].lo`.
4. It computes `computed.ld = __floatditf(tests[i].input)`.
5. It compares the computed double-double high and low words against the expected row and fails on the first mismatch.

This chunk therefore affects execution only by adding expected input/output cases to that loop.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- At compile time it increases the static size of the `tests[]` array.
- At runtime the harness reads these rows sequentially; it does not mutate them.
- The expected state for every row is a zero low component and a precisely spelled hexadecimal high `double`. Any spelling or rounding change in a literal changes the expected bit pattern used by the equality comparison.
- Adjacent rows frequently pair a positive input with a negative input whose hex representation is the two's-complement counterpart near the same magnitude. The negative expected value is usually one least-step past the positive magnitude, reflecting signed integer conversion rather than unsigned interpretation.

## Dependencies

- The row type comes from the earlier `struct testCase` declaration in the same header.
- `INT64_C` depends on `<stdint.h>` being included by the harness before this header.
- Hex floating constants require a C compiler mode that supports C99-style hexadecimal floating literals.
- The data is consumed by `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c`, which declares `COMPILER_RT_ABI long double __floatditf(int64_t);`.
- The expected `long double` layout depends on the PPC test's `DD.h` union/helper, where an IBM double-double value is inspected as two `double` components.
- The test is PPC-specific and requires the PowerPC64 little-endian target condition from the harness.

## Risks And Invariants

- The largest risk is silent corruption of generated test data. A single changed digit in the integer literal or hex floating literal can make a valid `__floatditf` implementation fail, or let an incorrect implementation pass for that case.
- The `lo` field is uniformly zero in this chunk. Introducing a nonzero low component would change the intended class of cases and should be justified against the double-double conversion model.
- Because inputs are stored in a `uint64_t` field but passed to an `int64_t` parameter, preserving the exact 64-bit hex spelling matters for negative cases.
- The line range is not syntactically standalone. It starts and ends in the middle of the array initializer, so chunk-local parsing must include surrounding lines or wrap the fragment artificially.
- Equality comparison in the harness is exact on `double` components. The expected literals must preserve their precise hexadecimal form; decimal rewrites or formatter-driven changes would be risky.
- The visible data is ordered by increasing positive-magnitude clusters interleaved with signed negative companions. Reordering would probably not change harness semantics, but would make generated-data diffs and cross-chunk validation harder.

## Unresolved Cross-Chunk References

- The `struct testCase` declaration and opening `tests[]` initializer are before this chunk.
- The array continuation, closing brace, and `numTests` definition are after this chunk.
- The immediately preceding row at line 4475 is the negative companion for line 4474; this chunk begins at the next positive row, so the positive/negative grouping context crosses the lower boundary.
- The row at line 8787 is the negative companion for the final visible positive row at line 8786, so the final pair is split across the upper boundary.
- The actual implementation of `__floatditf`, the `DD` representation details, and the harness's full include setup are outside the requested source range.


### chunk_341804a6efd5_0003 lines 8787-13027

# Chunk Research: chunk_341804a6efd5_0003

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 8787-13027

## Scope

This chunk is a middle slice of the large `tests[]` initializer for PowerPC `__floatditf` conversion test data. It contains 4,241 consecutive `struct testCase` rows. Each row has the shape `{ INT64_C(<input>), <expected_hi_double>, <expected_lo_double> }`.

The slice is data-only. It defines no functions, macros, types, includes, declarations, or executable statements. The enclosing type and array declaration are before this range, and the array continues after this range.

The visible entries cover signed 64-bit inputs whose expected high double component has binary exponents `p+44`, `p+47`, and `p+48`:

- `p+44`: 1,843 rows.
- `p+47`: 1,788 rows.
- `p+48`: 610 rows in the visible range.

All visible `lo` fields are `0x0p+0`, so this chunk only exercises cases where the IBM double-double low component is zero.

## APIs And Data Defined

The chunk contributes test-vector elements to the global array declared earlier as:

- `struct testCase { uint64_t input; double hi; double lo; }`
- `struct testCase tests[] = { ... }`

The input field uses `INT64_C(...)` constants but is stored in a `uint64_t` member. Negative signed inputs are represented by their two's-complement 64-bit bit patterns, for example values starting with `0xffff...` or `0xfffe...`.

The expected result is represented as two C99 hexadecimal floating constants:

- `hi`: the expected high double component of the converted `long double`.
- `lo`: the expected low double component, always zero in this range.

Rows appear in positive/negative pairs. The visible slice has 2,120 positive `hi` entries and 2,121 negative `hi` entries because the requested line range starts on a negative member of a pair. Examples at the range edges:

- Starts at line 8787 with `0xffffefffffbf7eff` expected as `-0x1.00000408101p+44`.
- Continues immediately after previous `p+44` cases and later advances through `p+47`.
- Ends at line 13027 with `0xfffeffffbffffdfd` expected as `-0x1.000040000203p+48`.

## Control Flow

There is no local control flow in this chunk. Runtime flow is supplied by the test driver that includes the completed header and iterates the array:

1. The driver computes `numTests` from the full array size.
2. For each row, it assigns `expected.hi = tests[i].hi` and `expected.lo = tests[i].lo`.
3. It calls `__floatditf(tests[i].input)`.
4. It compares the returned `long double` as a double-double pair against the expected `hi` and `lo` fields.
5. A mismatch prints the input and expected/computed components and exits with failure.

This chunk affects the loop only by adding data rows and expected values; it does not choose branches directly.

## State And Data Effects

The chunk initializes static test data. It has no mutable state, no I/O, and no side effects by itself.

When consumed by the test driver, these rows become the expected oracle for signed 64-bit integer to IBM long double conversion in the mid/high magnitude region. Because all `lo` values are zero, this chunk checks exact representation in the high double for the selected input patterns, not nonzero residual behavior.

Important data invariants visible in this slice:

- The `input` bit pattern and the sign of `hi` are correlated: low positive patterns such as `0x000010...` have positive `hi`, while corresponding two's-complement patterns such as `0xffffeff...` have negative `hi`.
- Pairing is generally adjacent, with the negative expected magnitude offset by one integer step from the positive pattern because of two's-complement negation.
- Hex-float exponents increase by groups, but the chunk boundaries split groups; this range begins inside a `p+44` group and ends inside a `p+48` group.
- `lo` remains zero throughout this slice, while later parts of the file eventually contain nonzero low components for larger magnitudes.

## Dependencies

- Earlier lines in `floatditf_test.h` provide `struct testCase`, the `tests[]` declaration, and the first part of the initializer.
- Later lines in the same header continue the initializer, close the array, and define `static const int numTests = sizeof(tests) / sizeof(struct testCase);`.
- The constants require `<stdint.h>` or equivalent visibility for `uint64_t` and `INT64_C`; the test driver includes `<stdint.h>` before including test-data headers.
- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` declares `COMPILER_RT_ABI long double __floatditf(int64_t);`, includes the test data, includes `DD.h`, and performs the conversion comparison.
- `DD.h` provides the union or layout helper used to view an IBM `long double` as `hi` and `lo` double components.
- The implementation under test is compiler-rt's `__floatditf` builtin for signed 64-bit integer to `long double` conversion on PowerPC long-double targets.

## Risks And Invariants

- Any changed input literal or expected hex-float literal changes the test oracle. The file is mostly generated data, so manual edits are easy to make incorrectly and hard to review visually.
- The `input` member is `uint64_t`, while `__floatditf` takes `int64_t`; the test relies on preserving the 64-bit bit pattern when passing `tests[i].input` to the signed parameter.
- Boundary rows are partial with respect to the generation pattern. A chunk-local reader cannot validate pair completeness at lines 8787 or 13027 without neighboring chunks.
- All visible low components are zero. This should not be generalized to the full file, because later high-magnitude signed cases include nonzero `lo` values.
- The expected values use exact C99 hex floating syntax. Decimal rewrites, formatting changes that alter precision, or compiler modes that do not accept hex floats would affect the test.
- The row count contributes to `numTests`; adding or removing a comma/row in this range changes every later index and the total loop count.
- The surrounding test is PowerPC-specific and assumes IBM double-double layout through `DD.h`; interpreting the same data on an IEEE binary128 `long double` target would not test the same representation.

## Unresolved Cross-Chunk References

- Lines before 8787 contain the file's declarations and the earlier part of the same `tests[]` initializer, including the positive partner immediately before this chunk's first negative row.
- Lines after 13027 contain the rest of the `p+48` group, later exponent ranges, rows with nonzero `lo` components, the array terminator, and `numTests`.
- The exact generation algorithm or source used to choose these integer patterns is not present in this slice.
- The driver currently visible in `floatditf_test.c` declares `__floatditf` but includes `floatunditf_test.h`; whether this is an intentional local state, a known upstream issue, or outside this chunk's intended consumer contract is unresolved from this chunk alone.
- The implementation details of `__floatditf` and the `DD` helper layout are external to this header chunk.


### chunk_25ccdae7aea4_0004 lines 13028-17233

# Chunk Research: chunk_25ccdae7aea4_0004

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 13028-17233

## Scope

This chunk is a contiguous middle slice of the `tests[]` initializer for PPC `__floatditf` conversion test vectors. It contains 4,206 initializer rows, one row per `struct testCase` entry:

```c
{ INT64_C(<input bits>), <expected hi double>, <expected lo double> },
```

The visible rows begin at line 13028 with input `0x0001000040000208` and expected high component `0x1.000040000208p+48`. The requested chunk ends at line 17233 with input `0xfffdfffbfdfffbff` and expected high component `-0x1.0002010002008p+49`.

## APIs And Data Contract

The file-level contract, visible outside this chunk, defines:

```c
struct testCase {
	uint64_t input;
	double hi;
	double lo;
};

struct testCase tests[] = { ... };
static const int numTests = sizeof(tests) / sizeof(struct testCase);
```

Each row in this chunk supplies:

- `input`: a 64-bit integer constant wrapped in `INT64_C(...)`, although the field type is `uint64_t`. Values with top bits set encode negative `int64_t` inputs once passed to `__floatditf`.
- `hi`: the expected high `double` component of an IBM double-double `long double`.
- `lo`: the expected low `double` component. In this chunk every visible `lo` is `0x0p+0`.

The intended consumer pattern in the PPC harness is to convert each input with `__floatditf(int64_t)`, view the returned `long double` as a double-double pair through `DD`, and compare `computed.hi`/`computed.lo` against the row's `hi`/`lo`.

## Control Flow

There is no executable control flow in this chunk. It contributes data to a file-scope array initializer.

At runtime, the surrounding test harness is expected to:

1. Iterate `i` from `0` to `numTests - 1`.
2. Load `tests[i].input`, `tests[i].hi`, and `tests[i].lo`.
3. Call `__floatditf(tests[i].input)`.
4. Compare the returned double-double components with the expected `hi` and `lo`.
5. Print diagnostics and return failure on the first mismatch.

Because this chunk is pure initializer data, any behavioral change comes from data correctness, row ordering, type interpretation, or whether the header is actually included by the harness.

## State And Data Patterns

The 4,206 rows are balanced into 2,103 positive-looking inputs (`0x000...`) and 2,103 two's-complement negative-looking inputs (`0xfff...`). Rows are generally paired: a positive input is followed by its nearby negative counterpart.

The chunk spans two high-component exponent regions:

- Lines 13028-15825 continue expected high components with exponent `p+48`.
- Lines 15826-17233 switch to expected high components with exponent `p+49`.

The first `p+49` row is:

```c
{ INT64_C(0x0002000000000022), 0x1.000000000011p+49, 0x0p+0 },
```

The immediately preceding row is:

```c
{ INT64_C(0xfffe57ffffffffff), -0x1.a80000000001p+48, 0x0p+0 },
```

All rows in this chunk expect an exactly zero low double-double component. The high component carries the exact converted value at these magnitudes.

## Dependencies

Visible file and harness dependencies include:

- `INT64_C` from `<stdint.h>` or equivalent includes in the including translation unit.
- Hexadecimal floating constants for `double` expected values.
- `struct testCase` and `tests[]` defined earlier in this same header.
- `numTests`, defined after the full initializer, depends on the complete array across all chunks.
- PPC `DD.h`, which provides the double-double view used by the harness.
- `__floatditf(int64_t)`, the compiler-rt builtin under test.

## Risks

- **Header inclusion mismatch:** `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` includes `floatunditf_test.h`, and `rg` did not find an include of `floatditf_test.h` in the PPC test directory. If unchanged elsewhere, this signed test-vector header may not be exercised by the named PPC `floatditf` harness.
- **Signedness ambiguity:** `struct testCase.input` is `uint64_t`, but the builtin prototype consumes `int64_t`. Negative test cases rely on bit-preserving conversion from stored `uint64_t` values such as `0xfffd...` into signed inputs at the call site.
- **Literal macro mismatch:** The rows use `INT64_C(...)` for constants that can exceed positive `int64_t` range. This is common in low-level tests but depends on compiler handling of these constants and the destination `uint64_t` field.
- **Boundary sensitivity:** This chunk crosses from `p+48` to `p+49` expected high components at line 15826. Off-by-one edits or row loss around that boundary would reduce coverage of exponent transition behavior.
- **Zero low component assumption:** Every row in this chunk expects `lo == 0x0p+0`. If the implementation returns a mathematically equivalent but differently normalized double-double pair, the bit/component comparison in the harness would still fail.

## Unresolved Cross-Chunk References

- The opening of `tests[]`, the `struct testCase` declaration, and the first entries are in earlier chunks.
- The continuation of the initializer after line 17233 is in later chunks; the chunk ends mid-array, immediately before more `p+49` rows.
- The final `};` and `numTests` definition are outside this chunk and are required for the harness loop bounds.
- The generation method or intended ordering of these exhaustive-looking vectors is not visible in this chunk.
- The relationship between this signed header and the currently included `floatunditf_test.h` in `ppc/floatditf_test.c` needs confirmation from adjacent chunks or repository history.


### chunk_94646f1517e7_0005 lines 17234-21414

# Chunk Research: chunk_94646f1517e7_0005

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 17234-21414

## Scope

This chunk is a middle slice of the `tests[]` initializer for PPC `__floatditf` test cases. The file defines `struct testCase` at the top with three fields: `uint64_t input`, `double hi`, and `double lo`; the requested range contains only initializer rows for that array.

The chunk starts and ends on complete rows, but it does not include the array declaration, closing brace, or `numTests` definition. It contains 4,181 visible test cases.

## APIs And Data Defined

- No standalone API, function, type, macro, or symbol is declared in this range.
- The chunk contributes entries to the file-scope `struct testCase tests[]` array.
- Each entry has the shape `{ INT64_C(0x...), <hex-double hi>, 0x0p+0 }`.
- Inputs are 64-bit integer bit patterns. Values with a leading `0x000...` represent positive signed `int64_t` inputs; values with a leading `0xfff...` represent two's-complement negative signed inputs.
- Expected results are represented as IBM double-double `long double` components: `hi` is the high double and `lo` is the low double. In this chunk, every `lo` value is exactly `0x0p+0`.
- The visible exponent range for `hi` is `p+49` through `p+50`: 1,510 entries have `p+49` and 2,671 entries have `p+50`.
- The first visible row is input `0x0002000402000800` with expected high double `0x1.0002010004p+49`; the last visible row is input `0x0004208080000000` with expected high double `0x1.08202p+50`.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is external:

- A PPC test driver includes a test-data header, computes `__floatditf(tests[i].input)`, and compares the resulting IBM double-double high and low components against `tests[i].hi` and `tests[i].lo`.
- This chunk therefore participates only through sequential array iteration by index.
- There are no branches, loops, calls, casts, or local computations in the requested line range.

The row pattern is mostly paired: a positive input is followed by the adjacent negative two's-complement input with the corresponding negative high double. Because the line range starts and ends inside the larger generated sequence, the positive/negative count is not perfectly balanced inside this chunk alone: 2,091 visible rows have positive `hi`, and 2,090 visible rows have negative `hi`.

## State And Data Effects

- The data is initialized at program load as part of the global `tests[]` array.
- The chunk itself mutates no state and performs no I/O.
- Test outcome state is affected indirectly: an incorrect literal in this chunk can cause the driver to report a mismatch and return failure when it reaches that index.
- Positional state matters because `numTests` is computed later from the full array size; adding or removing rows in this chunk changes total iteration count and index-to-case alignment.

## Dependencies

- The `uint64_t` and `INT64_C` names depend on `<stdint.h>` being included by the translation unit before this header is compiled.
- `double` hexadecimal floating constants require a C compiler mode that accepts C99-style hex floating literals.
- The chunk depends on the `struct testCase` declaration and `tests[]` array opener at the top of `floatditf_test.h`, outside this range.
- The full file later defines `static const int numTests = sizeof(tests) / sizeof(struct testCase);`.
- Intended consumers are PPC compiler-rt builtin unit tests for signed 64-bit integer to IBM double-double `long double` conversion via `__floatditf`.
- The comparison representation depends on the PPC64LE IBM double-double layout used by `DD.h` or an equivalent union in the consuming test.

## Risks And Invariants

- This is dense generated oracle data. Manual edits are high risk because a syntactically valid row can still encode the wrong signed input or expected double-double value.
- The signedness of `input` is subtle: the field type is `uint64_t`, while the tested builtin takes `int64_t`. Negative tests rely on the consumer passing the stored bit pattern as a signed 64-bit argument.
- The all-zero `lo` component is an invariant for this chunk. If a future generated case needs nonzero low-double precision in this numeric band, the consuming comparison can handle it, but this chunk currently does not exercise that behavior.
- Pair ordering is an apparent invariant across most visible rows. Removing only one side of a pair would reduce signed coverage and may make generated-pattern audits harder.
- Hex floating constants encode exact expected double values; decimal reformatting or compiler/library parsing differences would undermine the purpose of the test oracle.
- The line range is not independently compilable because it is only part of an array initializer.

## Unresolved Cross-Chunk References

- The declaration of `struct testCase` and the opening of `tests[]` are before this chunk.
- Earlier and later chunks contain the surrounding generated cases for smaller and larger input magnitudes.
- The closing brace of `tests[]` and the `numTests` definition are after this chunk.
- The generator or mathematical derivation for these expected values is not visible in the requested range.
- The active PPC `floatditf` driver file should be checked with adjacent chunks or repository context: the visible `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` declares `__floatditf` but includes `floatunditf_test.h`, so direct consumption of this specific header is unresolved from this chunk alone.


### chunk_0eaca1e852ac_0006 lines 21415-25603

# Chunk Research: chunk_0eaca1e852ac_0006

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`  
Line range: 21415-25603

## Scope

This chunk is a contiguous middle slice of the large `tests[]` aggregate initializer in `floatditf_test.h`. It contains 4,189 initializer rows and no local preprocessor directives, type declarations, function definitions, loops, or closing table metadata. The enclosing declarations are outside this chunk: `struct testCase` and `struct testCase tests[] = {` appear near the top of the file, and the table closes later with `numTests`.

## APIs and Data Contract

- The visible API contribution is data-only: each row initializes one `struct testCase` entry with `{ input, hi, lo }`.
- `input` is written as an `INT64_C(0x...)` literal. In this file's enclosing contract, the field is `uint64_t input`, so high-bit values are preserved as exact two's-complement bit patterns for negative signed 64-bit inputs.
- `hi` and `lo` are C hexadecimal floating constants of type `double`. Together they represent the expected PowerPC/IBM long-double result as a double-double pair.
- The chunk covers expected `hi` exponents `p+50`, `p+53`, and `p+57`:
  - lines 21415-21805: `p+50` cases, mostly exact conversions with `lo == 0x0p+0`;
  - lines 21806-24491: `p+53` cases, where low-part compensation starts to appear around double precision boundaries;
  - lines 24492-25603: `p+57` cases, with many nonzero `lo` values for rounded or compensated results.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied by the including unit test, which is expected to iterate over `tests[]` and compare the builtin conversion result for each `input` against the `hi`/`lo` expected pair. Within this chunk, control-flow significance is encoded by row order only: all rows are part of the same initializer list, so removing a comma, brace, or row changes compilation or the test vector sequence consumed by the harness.

## State and Invariants

- The table continues from a previous chunk and continues into a later chunk; this range neither opens nor closes the initializer.
- Rows are arranged as near-paired positive and negative signed-64-bit bit patterns. In this slice there are 2,094 rows beginning with `0x0...` and 2,095 rows beginning with `0xf...`.
- `lo` is zero for 2,095 rows and nonzero for 2,094 rows. Nonzero `lo` values include positive residuals such as `0x1p+0`, `0x1p+4`, and negative residuals such as `-0x1p+0`, `-0x1.8p+1`, and `-0x1.2p+3`.
- The negative input rows are not simply sign-flipped expected results. Many negative cases include a distinct low component, for example negative `p+57` rows often use `lo == -0x1p+0`, and some rounded cases use positive low residuals despite a negative `hi`.

## Dependencies

- Requires the enclosing file's `struct testCase` definition with `uint64_t input`, `double hi`, and `double lo`.
- Requires standard integer support for `uint64_t` and `INT64_C`; this header does not include `<stdint.h>` itself in the visible file-level prologue, so the including test source must provide the necessary standard headers.
- Depends on compiler support for C hexadecimal floating constants.
- Depends on the PowerPC long-double test harness semantics: `hi`/`lo` are meaningful as the expected double-double representation for `floatditf` conversion tests, not as independent scalar expectations.

## Risks

- The data is dense generated-looking test material. Hand edits are high risk because nearby rows differ by one or a few low bits, and expected `lo` signs are not always intuitively derivable from the `hi` sign.
- Since this chunk is mid-initializer, any missing comma or brace affects the entire file and may be reported far from the actual edited line.
- The `INT64_C(0xf...)` patterns are intentionally stored in an unsigned field for signed-value interpretation later. Rewriting them as decimal values, changing macro use, or changing field type interpretation could silently alter the tested inputs.
- The `p+53` and `p+57` sections exercise precision boundaries where `lo` carries rounding compensation. Treating `lo == 0` as a default or normalizing negative residuals would remove key coverage.

## Unresolved Cross-Chunk References

- The exact start of the `tests[]` initializer and the `struct testCase` declaration are outside this chunk.
- The closing `};` and `static const int numTests = sizeof(tests) / sizeof(struct testCase);` are outside this chunk.
- The including C test file, builtin symbol under test, assertion logic, and interpretation of `input` as signed or unsigned are outside this header chunk.
- The generation strategy for this table is not visible here; adjacent chunks are needed to determine whether these rows are part of a systematic sweep, random corpus, or generated boundary-case matrix.


### chunk_889ea78fbdf5_0007 lines 25604-29802

# Chunk Research: chunk_889ea78fbdf5_0007

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 25604-29802

## Scope

This chunk is a middle slice of a large static test-vector header for PowerPC `long double` conversion testing. It contains only entries in `struct testCase tests[]`; no declarations, helper functions, preprocessor conditionals, or array boundaries are inside the requested range.

The visible entries map signed 64-bit integer bit patterns to an expected double-double representation split into `hi` and `lo` `double` fields. The chunk starts at input `INT64_C(0x0200000400204000)` and ends at `INT64_C(0x1000088000000080)`, with the surrounding file continuing both before and after this range.

## APIs And Data Defined

- The chunk contributes 4,199 initializer rows to the file-level `struct testCase tests[]` array declared earlier in the header.
- Each row has the same tuple shape: `{ INT64_C(input), hi, lo }`, where `input` is stored in the `uint64_t input` field even though `__floatditf` consumes it as an `int64_t` in the visible test driver.
- The expected result is encoded as two hexadecimal floating literals. `hi` is the leading double of the expected IBM/double-double `long double` value; `lo` is the low correction term.
- The rows in this chunk cover positive and negative two's-complement input patterns. Positive examples begin with `0x0200...` through `0x1000...`; paired negative examples commonly use complementary high patterns such as `0xfdff...` or `0xefff...`.
- The expected `hi` exponents visible in this slice are concentrated at `p+57` and `p+60`. The chunk includes 2,532 rows whose expected representation uses `p+57` and 1,667 rows using `p+60`.
- `lo` is often zero, but many rows intentionally exercise non-zero low terms such as `0x1p+1`, `0x1p+7`, `-0x1.8p+1`, and `0x1.fcp+6`, which are important for exact double-double rounding checks.

## Control Flow

There is no local runtime control flow in this chunk. Its control-flow role is data-driven:

1. A C test driver iterates from `i = 0` to `numTests - 1`.
2. For each row, it assigns `expected.hi = tests[i].hi` and `expected.lo = tests[i].lo`.
3. It computes `computed.ld = __floatditf(tests[i].input)`.
4. It compares the computed double-double halves against the row's expected `hi` and `lo` values and fails on the first mismatch.

The row ordering is therefore semantically relevant for diagnostics and coverage organization, even though individual entries are independent test cases.

## State And Side Effects

- This chunk defines immutable test data only. It does not mutate global state, perform I/O, allocate memory, or call any API.
- Runtime side effects are external to the chunk and occur only when the test driver consumes the table: calls to `__floatditf`, reads from `tests[]`, writes to local `DD` union variables, and diagnostic `printf` calls on mismatch.
- The chunk increases the size of the static `tests[]` object and therefore influences `numTests`, which is computed near the end of the header as `sizeof(tests) / sizeof(struct testCase)`.

## Dependencies

- Depends on the file-level `struct testCase` definition visible at the start of `floatditf_test.h`: `uint64_t input; double hi; double lo;`.
- Depends on `<stdint.h>` or equivalent definitions for `uint64_t` and `INT64_C`; in the visible PPC test driver, `<stdint.h>` is included before the test-vector header is expected to be included.
- Depends on C hexadecimal floating-literal support for exact `double` constants.
- Depends on the PPC/compiler-rt test convention that `long double` is represented and inspected through `DD`, whose `hi` and `lo` fields expose the double-double halves.
- Runtime validation depends on `COMPILER_RT_ABI long double __floatditf(int64_t)` from compiler-rt builtins and on the LIT requirement `target-is-powerpc64le` in the visible test source.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any change to an input literal, `hi`, or `lo` can silently alter exact-conversion coverage.
- The sign pairing matters. Many negative rows are not just the negated `hi`; the low term may differ because two's-complement input, conversion rounding, and double-double normalization interact.
- Non-zero `lo` rows are high-value edge cases. Replacing them with `0x0p+0` or mechanically deriving them from nearby rows would weaken coverage of low-half rounding.
- The table uses `INT64_C(...)` around values that may exceed the positive signed range. This is tolerated by the existing generated-style test data, but it is sensitive to compiler interpretation of integer constant typing and should not be casually rewritten.
- The chunk starts and ends in the middle of the array. Standalone analysis cannot prove complete pattern coverage or final array syntax; those are cross-chunk properties.
- Because the file is a large generated-style data table, manual edits are prone to off-by-one row movement, accidental row deletion, or mismatched positive/negative pairs.

## Unresolved Cross-Chunk References

- Lines before 25604 define `struct testCase`, open `tests[]`, and contain the earlier test-vector ranges leading into the `0x0200000400204000` entry.
- Lines after 29802 continue the `p+60` vector sequence beginning with additional `0x100008800...` and later `0x100080...` inputs before the array closes at line 38016.
- The closing `numTests` definition is outside this chunk at line 38018.
- The visible `floatditf_test.c` declares and calls `__floatditf`, but in this checkout it includes `floatunditf_test.h` rather than `floatditf_test.h`; no direct include of `floatditf_test.h` was found in the local PPC unit-test directory during this chunk review. Whether this header is intentionally unused, generated for alternate inclusion, or affected by a local include mismatch must be reconciled outside this chunk.
- The exact double-double layout and comparison mechanics come from `DD.h` and the test driver, not from this chunk.


### chunk_f243c2393151_0008 lines 29803-34029

# Chunk Research: chunk_f243c2393151_0008

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 29803-34029

## Scope

This chunk is a middle-to-late slice of the large PowerPC compiler-rt expected-result table for signed 64-bit integer to IBM double-double `long double` conversion. It contributes 4227 contiguous initializer rows to the already-open `struct testCase tests[]` array. The slice starts at line 29803 with input bit pattern `0xeffff77fffffff7f` and ends at line 34029 with input bit pattern `0xbffffffeeffbffff`.

The chunk is entirely declarative test data. It contains no function definitions, local variables, loops, branches, preprocessor directives, includes, or array closing syntax. All visible lines are initializer elements of the same three-field shape:

```c
{ INT64_C(<hex64>), <expected high double>, <expected low double> },
```

The visible cases focus on high-magnitude signed inputs whose expected high component is mostly around exponents `p+60` and `p+62`. These rows are far enough into the table that many values require a non-zero low component, including positive low residuals for positive inputs and both negative and positive residual encodings for negative two's-complement inputs.

## APIs And Data Contracts

- The chunk contributes to the file-level API-like data object `tests[]`, a global `struct testCase` array defined earlier in the header.
- Each row matches the file's `struct testCase` contract: `uint64_t input`, `double hi`, and `double lo`.
- The `input` field is written with `INT64_C(...)` hexadecimal constants, even though the struct field is `uint64_t`. Inputs with high bit set represent signed negative `int64_t` values when passed to `__floatditf`.
- The `hi` and `lo` fields are C hexadecimal floating constants. They are intended to match the two `double` fields of the PPC double-double `long double` representation, as exposed by `DD.h`.
- This chunk does not define or reference `numTests`; the final array size remains a cross-chunk concern.

The visible consuming driver is `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c`: it declares `COMPILER_RT_ABI long double __floatditf(int64_t)`, populates a `DD expected` value from `tests[i].hi` and `tests[i].lo`, calls `__floatditf(tests[i].input)`, and compares the resulting `DD` high and low components.

## Control Flow

There is no direct runtime control flow in this chunk. Its only execution effect is static initialization of part of `tests[]`.

At runtime, external control flow is supplied by the PPC test driver:

- iterate from `i = 0` to `numTests - 1`;
- read each row from `tests[]`;
- call `__floatditf` with the row's `input`;
- compare the computed `DD.hi` and `DD.lo` against the row's expected pair;
- print diagnostic output and return failure on the first mismatch.

Ordering is still significant for diagnostics and coverage continuity. Since the driver stops at the first failed row, any incorrect entry in this chunk can hide later failures in this same chunk or in chunk 9.

## State And Invariants

- This chunk mutates no state directly, but it expands the global `tests[]` array state initialized by the full header.
- All 4227 visible lines matched the expected initializer syntax during inspection.
- The rows continue a generated-looking positive/negative pairing pattern. Positive inputs below `0x8000000000000000` appear beside negative two's-complement inputs above it.
- The chunk starts immediately after chunk 7. Line 29802 contains a positive case for `0x1000088000000080`; this chunk begins with the corresponding nearby negative case `0xeffff77fffffff7f`, so pair boundaries can cross chunk boundaries.
- The chunk ends immediately before chunk 9. Line 34030 continues with the next positive case `0x4000000110080000`, so the final negative row in this chunk is also part of a cross-boundary sequence.
- The expected high-double exponents in this chunk are concentrated at `p+60` and `p+62`; no `p+61` rows were visible in this range.
- Many rows have `lo = 0x0p+0`, but non-zero residuals are common. Examples include small positive residual powers such as `0x1p+0`, `0x1p+4`, and `0x1p+9`, negative residuals such as `-0x1p+0`, `-0x1.08p+5`, and boundary-compensation residuals such as `0x1.fcp+6` or `0x1.ffp+8`.
- Some negative input rows have a negative `hi` but positive `lo`, for example line 29803. This is consistent with double-double normalization near rounding boundaries, not a simple sign mirroring of the previous positive row.

## Dependencies

Visible direct dependencies:

- `struct testCase` and `tests[]` are defined earlier in the same header.
- `uint64_t` and `INT64_C` must be provided by the including translation unit, normally through `<stdint.h>`.
- The compiler must support C hexadecimal floating constants.

Visible repository-level dependencies:

- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/DD.h` defines the `DD` union that interprets `long double` as `{ double hi; double lo; }`.
- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` is the nearby signed-conversion driver that loops over `tests[]` and `numTests`.
- The runtime function under test is `__floatditf(int64_t)`, implemented in compiler-rt for PPC long-double conversion.
- Later lines of this same header must close `tests[]` and define `static const int numTests = sizeof(tests) / sizeof(struct testCase);`.

One unresolved integration detail remains visible outside the chunk: the nearby `ppc/floatditf_test.c` includes `"floatunditf_test.h"` rather than `"floatditf_test.h"`, even though it declares and calls signed `__floatditf`. This chunk cannot determine whether that is intentional, generated-test drift, or a copy/paste defect.

## Risks And Edge Cases

- Boundary risk: the chunk begins and ends inside logical input-pair sequences, so chunk-local review cannot validate all adjacent positive/negative relationships.
- Signedness risk: the table stores signed inputs through a `uint64_t` field and later passes them to an `int64_t` parameter. The test relies on the intended two's-complement reinterpretation for high-bit-set constants.
- Literal risk: large `INT64_C(0x...)` constants with the high bit set can depend on compiler and `<stdint.h>` macro behavior for type selection and diagnostics.
- Representation risk: expected `hi`/`lo` values encode IBM double-double layout. They are not portable expectations for IEEE binary128 or non-PPC `long double`.
- Precision risk: rows with non-zero `lo` are sensitive to exact normalization and rounding of the compiler-rt implementation. Seemingly small changes in `hi` can require compensating changes in `lo`.
- Maintenance risk: because this is a huge generated-looking table, manual edits are easy to misorder or mistype. A single malformed line can break compilation of the full test; a single wrong literal can cause an early runtime failure.
- Harness-risk outside this chunk: the visible signed test driver's diagnostic string says `__floatunditf`, and its include currently references `floatunditf_test.h`; both can mislead triage or prevent this header's rows from being exercised by that specific driver.

## Unresolved Cross-Chunk References

- Lines before 29803 define `struct testCase`, open `tests[]`, and provide earlier initializer rows. This chunk depends on that open array context.
- Chunk 7 owns line 29802, which appears to be the positive-side neighbor for this chunk's first negative row.
- Chunk 9 owns line 34030 and later rows, continuing the sequence that starts at this chunk's end.
- The `tests[]` closing brace and `numTests` definition are outside this chunk, near the end of the file.
- Whole-file research must confirm whether `floatditf_test.h` is actually included by the signed PPC test driver or whether the observed `"floatunditf_test.h"` include is an integration bug.
- Whole-file research must also validate the full distribution of exponent bands and low-component normalization patterns across all nine chunks.

## Summary

Lines 29803-34029 are a data-only segment of the PPC signed 64-bit to double-double conversion fixture. The chunk adds 4227 expected `input`, `hi`, and `lo` rows to the global `tests[]` array, mainly covering high-magnitude values around `p+60` and `p+62` with many non-zero low residuals. Its main risks are cross-boundary pair interpretation, exact PPC double-double representation assumptions, and the unresolved include mismatch in the visible signed test driver.


### chunk_2fbdf77711d5_0009 lines 34030-38018

# Chunk Research: chunk_2fbdf77711d5_0009

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 34030-38018

## Scope

This chunk is the final slice of `floatditf_test.h`. It starts in the middle of the `tests[]` initializer and runs through the closing `};` plus:

```c
static const int numTests = sizeof(tests) / sizeof(struct testCase);
```

The chunk contains no function bodies and no local branching logic. Its behavior is entirely data-driven: each row provides one `struct testCase` initializer for the signed 64-bit integer to IBM PowerPC double-double `long double` conversion test.

## APIs And Data Shape

The rows in this chunk use the file-level schema defined before the chunk:

```c
struct testCase {
	uint64_t input;
	double hi;
	double lo;
};
```

Each initializer has the shape:

```c
{ INT64_C(<64-bit hex bits>), <expected high double>, <expected low double> },
```

The exposed symbols completed by this chunk are:

- `tests`: the file-level test case array begun before line 34030 and closed at line 38016.
- `numTests`: a `static const int` count derived from `sizeof(tests) / sizeof(struct testCase)` at line 38018.

Although `input` is declared as `uint64_t`, this header uses `INT64_C(...)` constants. Values with the high bit set, such as `0xbffffffb...` and `0x8bffffffffffffff`, represent the two's-complement bit patterns for negative `int64_t` test inputs when consumed by the signed `__floatditf(int64_t)` test driver.

The `hi` and `lo` fields are C99 hexadecimal floating constants. Together they encode the expected PowerPC double-double `long double` result as two `double` words, matching the `DD` union used by the test harness.

## Covered Test Values

This chunk covers large-magnitude signed integer conversion cases near exponent `+62`, from:

- First chunk row at line 34030: `0x4000000110080000`, expected `hi = 0x1.00000004402p+62`, `lo = 0x0p+0`.
- Final data rows at lines 38014-38015: `0x7400000000000000` and `0x8bffffffffffffff`, expected `+/-0x1.dp+62` with the negative low word `-0x1p+0`.

The range is not a simple linear sweep. It is a generated-looking set of boundary and perturbation cases around large signed values. The visible clusters include:

- Values just above `0x4000000000000000`, where many expected high words are near `0x1.000000...p+62`.
- Paired positive and negative bit patterns, usually adjacent rows, where the negative case is the signed complement counterpart and often has a low component such as `-0x1p+0`, `-0x1.2p+3`, or a positive carry-style residual like `0x1.ffp+8`.
- Low-bit perturbations around the same high magnitude, for example inputs ending in `...0001`, `...0002`, `...0004`, `...0010`, `...0080`, `...0200`, and similar powers or combinations.
- Higher clusters around `0x4800...`, `0x6000...`, `0x6100...`, and `0x7000...`, ending near `0x7400000000000000`.

The chunk includes 3,986 initializer rows from lines 34030-38015, then closes the array and computes the count.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow is supplied by `floatditf_test.c`, which:

- Iterates from `i = 0` to `i < numTests`.
- Copies `tests[i].hi` and `tests[i].lo` into an expected `DD`.
- Calls `__floatditf(tests[i].input)`.
- Compares the computed double-double `hi` and `lo` words for exact equality.
- Returns failure on the first mismatching row.

Because this chunk terminates the array and defines `numTests`, any syntax error, missing comma, missing closing brace, or incorrect array count would affect all consumers of the header, not only these tail rows.

## State

The state contributed by this chunk is static test data. There is no mutation in the header itself.

Important state properties:

- `tests` is a non-`const` global array as declared earlier in the file, but the intended use is read-only test data.
- `numTests` is `static const int`, giving internal linkage to each translation unit including the header.
- The line order is significant only because the driver reports and stops on the first failure; it does not otherwise encode control dependencies.
- The final `numTests` value depends on every chunk of the same array, including rows before line 34030.

## Dependencies

Visible and inferred dependencies for this chunk:

- Earlier lines of `floatditf_test.h` define `struct testCase` and open `struct testCase tests[] = {`.
- `stdint.h` is needed for `uint64_t` and `INT64_C`; the including `.c` file includes it before this header in the observed test harness.
- C99 hexadecimal floating-point literal support is required for `0x1...p+62` constants.
- The PowerPC double-double layout is interpreted through `DD.h`, where a `long double` is viewed as `{ double hi; double lo; }`.
- The consuming API is `COMPILER_RT_ABI long double __floatditf(int64_t);` in `floatditf_test.c`.

## Risks

- The chunk begins mid-initializer table. It cannot compile or be reasoned about independently without the declaration and opening brace from earlier chunks.
- The `input` field is `uint64_t` while `__floatditf` accepts `int64_t`. Rows above `INT64_MAX` rely on the consuming compiler/platform interpreting the stored bit pattern as the intended negative signed value when passed to `__floatditf`.
- Expected `hi`/`lo` values are exact double-double bit-level expectations. Small changes to long double representation, endianness assumptions, or the `DD` union layout would invalidate comparisons.
- Most rows are generated numeric data with no comments. Manual edits are high-risk because nearby positive/negative rows encode subtle rounding and residual-low-word behavior.
- The associated test driver currently prints `__floatunditf` in its error message and was observed to include `floatunditf_test.h`, not this header. That cross-file mismatch is outside this chunk but relevant when tracing whether these data rows are actually exercised by `floatditf_test.c`.

## Unresolved Cross-Chunk References

- The `struct testCase` definition and `tests[]` array opening are before line 34030.
- All rows before line 34030 contribute to the same `tests` array and to the `numTests` value computed here.
- The first row in this chunk continues the numeric sequence from line 34029; the local pattern only makes full sense with the preceding cluster.
- There is no next data chunk after this range: line 38016 closes the initializer, line 38018 defines `numTests`, and the file ends at line 38018.

