# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_08168e273c03_0001: lines 1-4438
- chunk_5dc31d2f9080_0002: lines 4439-8721
- chunk_2af9e5c50a4c_0003: lines 8722-12956
- chunk_fe67194b0a86_0004: lines 12957-17191
- chunk_79164ae89920_0005: lines 17192-19014

## Synthesized Findings

### chunk_08168e273c03_0001 lines 1-4438

# Chunk Research: chunk_08168e273c03_0001

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h`
Line range: 1-4438

## Scope

This chunk is the beginning of a large PowerPC-specific compiler-rt test data header for `__floatunditf`, the runtime helper that converts an unsigned 64-bit integer to `long double`. It defines the table element shape and opens the global test vector array, then provides the first 4,431 initializer rows.

The chunk is not a standalone translation unit and is not even a complete initializer by itself: line 7 opens `struct testCase tests[] = {`, and line 4438 is still inside that initializer. The array closes much later in the file, followed by `numTests`.

## APIs And Data Definitions

Lines 1-5 define:

```c
struct testCase {
	uint64_t input;
	double hi;
	double lo;
};
```

The fields model one expected IBM double-double `long double` result:

- `input`: unsigned 64-bit operand passed to `__floatunditf`.
- `hi`: expected high `double` component of the resulting PowerPC `long double`.
- `lo`: expected low `double` component.

Line 7 starts the global array:

```c
struct testCase tests[] = {
```

Lines 8-4438 are initializer records of the form:

```c
{ UINT64_C(<hex input>), <hex-float high double>, 0x0p+0 },
```

Within this chunk every `lo` value is `0x0p+0`; no low residual component is exercised here. The represented inputs begin at `0x0000000000000061` and, by the chunk boundary, reach `0x0000100004000060`. The `hi` literals cover binary exponents visible as `p+6`, `p+10`, `p+13`, `p+17`, `p+18`, `p+22`, `p+26`, `p+29`, `p+31`, `p+35`, `p+37`, `p+38`, `p+40`, `p+43`, and `p+44`.

## Control Flow

There is no executable control flow in this header chunk. It contributes static test data consumed by `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.c`.

The external harness includes this header, then iterates `for (i = 0; i < numTests; ++i)`, assigns `expected.hi` and `expected.lo` from `tests[i]`, computes `computed.ld = __floatunditf(tests[i].input)`, and fails if either `computed.hi` or `computed.lo` differs exactly from the expected double components.

## State

The chunk introduces mutable global storage through `struct testCase tests[]`; it is not declared `static` or `const` in the header. In normal use the header is included by only the single PowerPC test C file, so this does not create multiple-definition pressure.

The table state is append-only data. This chunk opens the array and appends 4,431 records, but the full array size is unknown until later chunks close the initializer and define `numTests`.

## Dependencies

This chunk depends on prior declarations supplied by the including translation unit:

- `uint64_t` from `<stdint.h>`.
- `UINT64_C` from `<stdint.h>`.
- C99 hexadecimal floating literals for the expected `double` values.
- PowerPC IBM double-double layout assumptions from the consuming harness and `DD.h`, where `long double` is overlaid with `{ double hi; double lo; }`.

Runtime behavior depends on:

- `__floatunditf(uint64_t)`, declared in the test C file with `COMPILER_RT_ABI`.
- `DD` from `DD.h` to compare the returned `long double` as two `double` fields.
- The test requirement `target-is-powerpc64le`, because the component order and representation are target-specific.

## Risks

- The header has no include guard and defines global objects, so it is safe only under the intended single-include test pattern.
- Exact `double` component comparison is intentionally strict; any change in IBM long-double representation, endian assumptions, or component ordering will cause failures unrelated to the numeric value alone.
- The table is generated-looking and very large. Manual edits risk silent corruption of expected literals, duplicated rows, or broken numeric coverage.
- Because this chunk ends mid-array, reviewing or transforming it independently can misread the syntax as incomplete. The closing brace and `numTests` definition are outside this range.
- This chunk contains only `lo == 0x0p+0` cases, so it does not cover conversions that require a nonzero low double-double component. Those appear to be handled by later table ranges.

## Unresolved Cross-Chunk References

- The array initializer continues at line 4439 with more rows beginning at `0x0000100004000200`; later chunks are needed for the rest of the generated test coverage.
- The array terminator `};` and `static const int numTests = sizeof(tests) / sizeof(struct testCase);` are outside this chunk.
- Nonzero `lo` expectations are not visible in this chunk, so the transition point where the table begins testing double-double residuals must be found in a later chunk.
- The origin or generator for these vectors is not visible in the chunk; no comments here explain the selection strategy or expected coverage model.


### chunk_5dc31d2f9080_0002 lines 4439-8721

# Chunk Research: chunk_5dc31d2f9080_0002

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h`
Line range: 4439-8721

## Scope

This chunk is a contiguous middle segment of the `tests[]` initializer for the PowerPC double-double `long double` conversion tests. The visible source contains 4,283 table rows. Each row has the same schema:

```c
{ UINT64_C(<uint64 input>), <expected high double>, 0x0p+0 },
```

The first visible row is input `0x0000100004000200` with expected high component `0x1.000040002p+44`. The last visible row is input `0x00020020000a0000` with expected high component `0x1.00100005p+49`. All visible rows use `0x0p+0` as the low double-double component.

## APIs And Data Model

This chunk does not define new functions, macros, or types. It contributes entries to the already-open global `tests[]` array whose element type is visible earlier in the file as:

```c
struct testCase {
	uint64_t input;
	double hi;
	double lo;
};
```

Each visible row provides:

- `input`: a 64-bit unsigned integer literal wrapped in `UINT64_C`, keeping literal width portable for C compilation.
- `hi`: the expected high `double` component of a PowerPC double-double `long double` result after converting `input`.
- `lo`: the expected low `double` component. In this line range it is always zero.

The data is consumed by external test drivers that include this header. The visible adjacent consumers are `floatunditf_test.c`, which calls `__floatunditf(uint64_t)`, and `floatditf_test.c`, which calls `__floatditf(int64_t)` while reusing this same table.

## Control Flow

There is no executable control flow inside this chunk. Runtime behavior is data-driven by the including test driver:

1. The driver computes `numTests` from the full `tests[]` array, defined after the closing brace outside this chunk.
2. It iterates over every table entry.
3. It assigns `tests[i].hi` and `tests[i].lo` into a `DD expected` union/struct representation.
4. It calls the conversion builtin with `tests[i].input`.
5. It compares the computed high and low double components for exact equality.

For this chunk specifically, every row asserts an exact integer-to-long-double conversion where the double-double low component should remain zero. This is expected for the visible input magnitude range because all listed integers remain exactly representable in the high `double` component.

## State And Coverage

The chunk is pure static test data. It mutates no state at runtime, but it materially expands the global test corpus. The visible rows are monotonic by input value and span several binary-exponent bands:

- `p+44`: 880 rows, from `0x0000100004000200` through the `0x000019...` region.
- `p+47`: 894 rows, beginning around `0x0000800000000011`.
- `p+48`: 1,704 rows, beginning around `0x0001000000000005`.
- `p+49`: 805 rows, ending at `0x00020020000a0000` within this chunk.

The rows sample sparse bit patterns rather than every integer. The pattern emphasizes combinations of set bits at different positions, which exercises mantissa placement and exponent normalization paths in the conversion builtins. The chunk begins and ends inside ongoing exponent groups; it is not a semantic boundary of the table.

## Dependencies

Visible dependencies from the chunk and nearby context are:

- `UINT64_C` from `<stdint.h>`, included by the C drivers before including this header.
- Hexadecimal floating constants, requiring a compiler mode that accepts C99-style hex floats.
- `struct testCase tests[]`, opened before line 4439 and closed after this chunk.
- `numTests`, computed after the array terminator outside this chunk.
- `DD` from `DD.h`, used by the drivers to compare PowerPC double-double components.
- Compiler-rt builtins `__floatunditf` and `__floatditf`, declared in the separate C test files.
- PowerPC64 little-endian test environment, as declared by the drivers with `REQUIRES: target-is-powerpc64le`.

## Risks

- Because this is generated-looking static data, a single typo in any `input` or `hi` literal can create a hard-to-debug exact-comparison failure without any local code context.
- All visible `lo` values are zero. That is appropriate for exact high-double representations in this range, but it means this chunk does not independently exercise nonzero low double-double tails.
- The same unsigned table is reused by `floatditf_test.c` for signed conversion. Values in this chunk are positive and below the signed overflow boundary, so they are compatible with signed conversion coverage, but the signed-specific negative cases must be elsewhere.
- The table depends on host/compiler interpretation of hexadecimal floating constants and PowerPC double-double layout through `DD`; portability assumptions live outside this chunk.
- The chunk boundaries split the array in the middle of rows grouped by exponent/input magnitude. Any merge or regeneration process must preserve order across chunk boundaries.

## Unresolved Cross-Chunk References

- The declaration of `struct testCase` and the start of `tests[]` are before this chunk.
- The array closing brace and `static const int numTests = sizeof(tests) / sizeof(struct testCase);` are after this chunk.
- The nonzero-low-component cases, if present, are outside this chunk.
- Inputs immediately before line 4439 continue the `p+44` region. Inputs immediately after line 8721 continue the `p+49` region starting at `0x0002002000400000`.
- The origin or generator for these test vectors is not visible in this chunk.


### chunk_2af9e5c50a4c_0003 lines 8722-12956

# Chunk Research: chunk_2af9e5c50a4c_0003

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h`  
Line range: 8722-12956

## Scope And Role

This chunk is a contiguous middle slice of the `tests[]` initializer for the PowerPC compiler-rt builtin test data used by `floatunditf_test.c`. The header defines `struct testCase { uint64_t input; double hi; double lo; };`, then initializes `struct testCase tests[]`; this range contributes 4,235 rows to that array and does not declare new types, functions, macros, or control structures.

Each visible row maps one unsigned 64-bit integer input to the expected IBM double-double `long double` representation produced by `__floatunditf(uint64_t)`. The second field is the expected high `double`; the third field is the expected low `double`. The harness later compares both components exactly through the `DD` union-like helper in `DD.h`.

## APIs And Data Exposed

- The chunk contributes entries to the global `tests[]` array declared near the top of the header.
- Entries use `UINT64_C(...)` for 64-bit integer literals and C99 hexadecimal floating constants for exact `double` values.
- The visible input range begins at `0x0002002000400000` and ends at `0x0200004220000000`.
- The expected high-double exponents visible in this chunk are `p+49`, `p+50`, `p+53`, and `p+57`.
- The `lo` field is usually `0x0p+0` in the `p+49` and `p+50` parts, starts carrying one-unit residuals around the `p+53` precision boundary, and becomes more common in the `p+57` cases where the converted integer has bits below the high double's retained precision.
- Some low components are negative, for example cases where the high component is rounded upward and the low component compensates downward.

## Control Flow

There is no executable control flow in this header chunk. Control flow is supplied by `floatunditf_test.c`, which includes this header, iterates `for (i = 0; i < numTests; ++i)`, assigns `expected.hi` and `expected.lo` from `tests[i]`, calls `__floatunditf(tests[i].input)`, and fails if either double component differs.

Within this chunk, the only ordering behavior is data ordering: rows are emitted as a dense, generated-looking sequence of unsigned input patterns and expected results. The row order is significant only because the harness traverses the array in declaration order and reports the failing input value.

## State And Invariants

- This chunk stores immutable test-vector data only. There is no mutable state, no static local state, and no side effect in the chunk itself.
- Every row has exactly three fields matching `struct testCase`: unsigned input, expected high double, expected low double.
- The high and low fields encode an IBM double-double value. The expected `long double` value is represented by assigning those two doubles into `DD expected`, not by evaluating a single `long double` literal in the table.
- Rows with `lo == 0x0p+0` expect the high double alone to represent the converted integer exactly.
- Rows with nonzero `lo` test the double-double residual path. Positive low components preserve dropped lower bits; negative low components compensate cases where the high double rounded above the exact integer.
- The table relies on exact hexadecimal floating literals. Decimal conversion or formatting churn would be a semantic change, not a cosmetic one.
- The array remains open at both ends of this chunk: the declaration starts before line 8722 and the closing `};` plus `numTests` definition occur after this range.

## Dependencies

- `floatunditf_test.c` declares `COMPILER_RT_ABI long double __floatunditf(uint64_t);`, includes this header, includes `DD.h`, and performs the exact component comparison.
- `DD.h` supplies the PowerPC IBM double-double view used to assign/read `long double` as `hi` and `lo` doubles.
- `<stdint.h>` supplies `uint64_t` and `UINT64_C`; it is included by the C test before this header is included.
- The test has a `target-is-powerpc64le` requirement, so the table is tied to the platform ABI and double-double layout expected by the PowerPC compiler-rt builtins tests.
- The final `numTests` value is computed outside this chunk with `sizeof(tests) / sizeof(struct testCase)`, so every row in this chunk directly increases the executed test count.

## Risks And Edge Cases

- A single literal typo can silently change a strict expected result and cause either a false failure or a missed conversion regression.
- The nonzero `lo` cases are the highest-risk rows because they test precision beyond one binary64 component. They include positive low parts such as `0x1p+0`, `0x1p+4`, and larger residuals, plus negative compensating residuals such as `-0x1p+0` and `-0x1p+4`.
- Chunk-local validation cannot confirm that the generated sequence is complete; neighboring chunks provide the prior and subsequent input patterns.
- Because this is a header defining actual objects, including it from more than one translation unit in the same linked test would create duplicate definitions. The current harness includes it once.
- Exact comparison of double-double components means equivalent numeric `long double` values with a different high/low split would still fail. That is intentional for ABI-level builtin testing but makes the data sensitive to representation conventions.
- The chunk crosses precision regimes. Rows before `p+53` mostly exercise exact binary64 representability; later rows exercise rounding and residual construction for unsigned 64-bit inputs.

## Unresolved Cross-Chunk References

- Earlier chunks contain the start of `struct testCase`, the `tests[]` declaration, and all rows before input `0x0002002000400000`.
- Later chunks continue the table after input `0x0200004220000000`, close `tests[]`, and define `static const int numTests`.
- The table generation method is not visible in this chunk. Whether the inputs are exhaustive for selected bit patterns or generated by a script must be inferred from adjacent project history or external generation tooling.
- The implementation of `__floatunditf` is outside this test-data header; this chunk only defines expected observable results.
- This is only a chunk report. It does not merge adjacent chunk reports and does not mark any checklist item complete.


### chunk_fe67194b0a86_0004 lines 12957-17191

# Chunk Research: chunk_fe67194b0a86_0004

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h`  
Line range: 12957-17191

## Scope

This chunk is a middle slice of the large `struct testCase tests[]` initializer in `floatunditf_test.h`. It contains 4,235 consecutive test-vector rows and no declarations, functions, preprocessor directives, comments, loops, or branch logic of its own.

Each row has the same shape:

`{ UINT64_C(<uint64 input>), <expected high double literal>, <expected low double literal> },`

The visible input range starts at `0x0200004280000000` and ends at `0x4000001000802000`. The expected high component transitions through binary exponents `p+57`, `p+60`, and `p+62`, with 1,115 rows at `p+57`, 2,513 rows at `p+60`, and 607 rows at `p+62`. The line range begins and ends in the middle of the enclosing array, so its syntactic validity depends on earlier and later chunks.

## APIs And Exports

- This chunk contributes data entries to the file-level `tests[]` array declared earlier in the same header as `struct testCase tests[]`.
- The data model depends on the file-level `struct testCase` definition with fields `uint64_t input`, `double hi`, and `double lo`.
- No standalone API, symbol, macro, type, or helper is introduced in these lines.
- The effective exported surface is the enlarged `tests[]` initializer consumed through the included header by `ppc/floatunditf_test.c`.

The consuming PPC unit test includes this header, computes `numTests` near the end of the header, and iterates every `tests[i]` entry. For each row, it calls `__floatunditf(tests[i].input)` and compares the resulting double-double `long double` representation against `tests[i].hi` and `tests[i].lo`.

## Control Flow

There is no local executable control flow in this chunk. Runtime behavior is induced by the external test harness:

1. `ppc/floatunditf_test.c` includes `floatunditf_test.h`.
2. The harness loops from `i = 0` to `i < numTests`.
3. For each initializer row, the harness copies `hi` and `lo` into an expected `DD` union-like object.
4. It calls `__floatunditf` with the row's `uint64_t input`.
5. It compares both double components exactly and reports the first mismatch.

Within this chunk, ordering still matters because rows are part of a generated or exhaustively enumerated table. The values generally progress upward by input magnitude and by selected bit-pattern perturbations around representable double-double boundaries.

## State And Data Model

The state represented here is expected output for converting unsigned 64-bit integers to the PowerPC double-double `long double` format used by compiler-rt's `__floatunditf` builtin test.

- `input`: a 64-bit unsigned integer literal wrapped in `UINT64_C(...)`.
- `hi`: the expected high `double` component, written as a C hexadecimal floating literal.
- `lo`: the expected low `double` component, also written as a C hexadecimal floating literal.

The chunk emphasizes high-magnitude unsigned integer regions where a single IEEE double cannot represent every integer exactly and the low component is needed to preserve the double-double result. Of the 4,235 rows, 2,881 have `lo == 0x0p+0`, 1,354 have a nonzero low component, and 63 visible rows use a negative low component. Negative lows appear where the nearest chosen high component overshoots the exact integer value and the low component compensates downward, such as rows around `0x0200400000000014`, `0x1000000000000980`, and `0x4000001000000600`.

The `p+57` block begins at line 12957 and continues until the transition to `p+60` at line 14072. The `p+60` block continues until the transition to `p+62` at line 16585. The chunk ends before the `p+62` coverage in the file is complete.

## Dependencies

This chunk depends on surrounding file context for:

- The `struct testCase` declaration at the top of `floatunditf_test.h`.
- The opening `struct testCase tests[] = {` initializer before this line range.
- Later rows, the closing `};`, and `static const int numTests = sizeof(tests) / sizeof(struct testCase);` after this line range.
- `<stdint.h>` being included by the C test before this header, so `uint64_t` and `UINT64_C` are available.
- `ppc/floatunditf_test.c`, which declares `COMPILER_RT_ABI long double __floatunditf(uint64_t);`, includes this header and `DD.h`, and performs exact component comparisons.
- `DD.h`, which supplies the representation used by the test harness to view a `long double` as high and low `double` components.

There are no direct includes or local compile-time guards inside this chunk.

## Risks And Fragility

- Because this is a massive initializer, a missing comma, malformed hexadecimal floating literal, or accidental row deletion in this range breaks compilation or silently changes test coverage for the full file.
- Exact equality on `double` components makes every literal significant. Normalizing, decimalizing, reformatting, or recomputing the `hi`/`lo` literals with a different rounding convention could create false failures even if the mathematical value looks close.
- The low component has meaningful sign. Mechanical edits that assume the low term is always nonnegative would corrupt negative compensation cases.
- The chunk boundaries split a single array. This range cannot be compiled or reasoned about as an independent C fragment.
- The table appears generated or systematically enumerated. Manual local changes risk breaking coverage regularity across bit positions and exponent regions that are only visible when merged with adjacent chunks.
- The harness reports the function name in its error path and stops on the first failing row, so bad data early in this chunk can hide later regressions during a single test run.

## Unresolved Cross-Chunk References

- The start of the `tests[]` declaration and the `struct testCase` type are outside this chunk and must be merged from earlier lines.
- The closing brace and `numTests` definition are outside this chunk, so the final array size and complete coverage cannot be determined from this range alone.
- Adjacent chunks are needed to verify continuity from the preceding `p+57` inputs into this chunk and from the final `p+62` row here into later `p+62` rows.
- The generation strategy for the selected input perturbations is not visible here. A merged or higher-level report should compare this chunk with neighboring ranges before drawing conclusions about exhaustive coverage.
- The exact ABI meaning of the `hi`/`lo` pair depends on `DD.h` and the PowerPC double-double `long double` representation used by the test C file.


### chunk_79164ae89920_0005 lines 17192-19014

# Chunk Research: chunk_79164ae89920_0005

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h`
Line range: 17192-19014

## Scope

This chunk is the final slice of the PowerPC compiler-rt `__floatunditf` unit-test data header. It remains inside the global `struct testCase tests[]` initializer for most of the range, then closes the array at line 19012 and defines `static const int numTests` at line 19014.

The visible data contains 1,820 table rows. Each row maps one `uint64_t` input to the expected IBM double-double `long double` representation split into two `double` values: `hi` and `lo`. The first row in this chunk is input `0x4000001000820000`, expected `hi = 0x1.000000400208p+62`, `lo = 0x0p+0`; the final row is input `0x7400000000000000`, expected `hi = 0x1.dp+62`, `lo = 0x0p+0`.

## APIs And Data Defined

- The chunk contributes initializer elements for the file-level `tests[]` object declared earlier in the same header as `struct testCase tests[]`.
- Each initializer has the shape `{ UINT64_C(input), hi_hex_float, lo_hex_float }`, matching the visible `struct testCase` fields `uint64_t input; double hi; double lo;`.
- Line 19014 defines `numTests` as `sizeof(tests) / sizeof(struct testCase)`. This is the only complete symbol definition visible in the chunk, and it exposes the final table length to the including test harness.
- There are no functions, macros, typedefs, includes, conditionals, or executable statements introduced in this range.

## Control Flow

This chunk has no local branches or loops. Runtime control flow is data-driven in `floatunditf_test.c`: the harness includes this header, iterates `for (i=0; i<numTests; ++i)`, calls `__floatunditf(tests[i].input)`, splits the returned `long double` through `DD`, and compares `computed.hi` and `computed.lo` exactly against the table row.

Because line 19014 computes `numTests` after the array closes, every row from this and earlier chunks participates in the loop. A malformed row in this chunk would not change control flow directly, but it would alter the oracle for one iteration and can cause the test executable to return failure.

## State And Data Effects

- The header defines static test data consumed at program startup; it has no mutable state and performs no reads or writes by itself.
- The table covers high unsigned 64-bit values whose expected double-double high components are around `p+62`, progressing from `0x1.000000400208p+62` through values such as `0x1.004...p+62`, `0x1.2...p+62`, `0x1.8...p+62`, `0x1.c...p+62`, and ending at `0x1.dp+62`.
- Most `lo` values are `0x0p+0`, indicating exactly representable high-double cases for the chosen inputs. Nonzero `lo` values exercise low-part residuals such as `0x1p+0` through `0x1p+9`, and five visible rows use negative residuals, including two `-0x1p+9` cases and two `0x48000000000002xx` cases with negative `p+8` residuals.
- The array ordering appears monotonic by input value and is semantically significant only as the order in which the harness reports the first failing case.

## Dependencies

- The header depends on earlier lines for the `struct testCase` definition and the opening `tests[]` initializer.
- `uint64_t` and `UINT64_C` are supplied by the including C file's `<stdint.h>` include; this header does not include it itself in the visible prologue.
- The including harness declares `COMPILER_RT_ABI long double __floatunditf(uint64_t);` and links against compiler-rt builtins.
- `DD.h` supplies the union or struct layout used by the harness to view a PowerPC `long double` as `hi` and `lo` doubles.
- The test is PowerPC64 little-endian gated by `// REQUIRES: target-is-powerpc64le` in `floatunditf_test.c`, so the expected split representation depends on the target ABI's double-double long-double format.
- The C compiler must accept hexadecimal floating constants and the exact `double` literal values used in the table.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any change to an input literal, expected `hi`, expected `lo`, sign, exponent, or suffix can silently turn a valid oracle into a false pass or false failure.
- `numTests` must remain after the complete array initializer. Moving it before line 19012 would make `sizeof(tests)` invalid for this incomplete array definition.
- The exact double-double split matters; comparing only the mathematical `long double` value would miss errors where `hi` and `lo` are differently normalized.
- `UINT64_C` is required for portability of large unsigned constants. Removing it can produce type-width or sign issues on some hosts.
- The chunk ends the header without an include guard. Multiple inclusion would redefine `struct testCase`, `tests`, and `numTests`; current usage relies on single inclusion by the test C file.
- The table is generated-style bulk data. Manual edits are hard to review by eye, especially around adjacent rows that differ by only one low bit and expected residual.

## Unresolved Cross-Chunk References

- Lines before 17192 contain the start of `struct testCase`, the opening of `tests[]`, and thousands of earlier conversion cases for smaller input ranges and the beginning of the `0x400000100...` region.
- The row immediately before this chunk, at line 17191, is part of the same monotonic input sequence and is needed to verify continuity at the chunk boundary.
- The actual `__floatunditf` implementation is outside this test header and outside this chunk; this range only defines expected results.
- The exact `DD` representation contract is in `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/DD.h`, not in this header.
- The final per-file report should merge this chunk with earlier chunks to describe the full generated table shape, total coverage distribution, and complete input range.

