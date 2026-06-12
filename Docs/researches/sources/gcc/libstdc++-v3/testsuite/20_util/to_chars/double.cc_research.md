# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5788236840e4_0001: lines 1-3690
- chunk_d9638e6dd09d_0002: lines 3691-7031
- chunk_04f257ed3a01_0003: lines 7032-9903
- chunk_b167777ade51_0004: lines 9904-13297
- chunk_b2a4c9ab4e11_0005: lines 13298-16916
- chunk_96f8280b5d82_0006: lines 16917-19770
- chunk_b11f9287d8d4_0007: lines 19771-23127
- chunk_3dd920163e7e_0008: lines 23128-26874
- chunk_81a60725563e_0009: lines 26875-29928
- chunk_43c5f55ed6d7_0010: lines 29929-32639
- chunk_75bcd2ca9cf7_0011: lines 32640-35437
- chunk_9cf515e380dc_0012: lines 35438-38768
- chunk_a7374f9d9201_0013: lines 38769-41759
- chunk_1fbb9e1d8b58_0014: lines 41760-44461
- chunk_fb8b03156f2d_0015: lines 44462-47381
- chunk_77dbe5850a3c_0016: lines 47382-50809
- chunk_72a02eea318c_0017: lines 50810-54404
- chunk_2cbe336b8d98_0018: lines 54405-57028

## Synthesized Findings

### chunk_5788236840e4_0001 lines 1-3690

# Chunk Research: chunk_5788236840e4_0001

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 1-3690

## Scope

This chunk is the beginning of a very large libstdc++ testsuite source for `std::to_chars` on `double`. It contains licensing and DejaGnu test directives, includes, the common testcase record type, the full unprecisioned/shortest testcase array, the full first scientific-precision testcase array, and the beginning of the second scientific-precision testcase array.

The requested range ends in the middle of a testcase initializer for `1e-275` in `double_scientific_precision_to_chars_test_cases_2[]`; line 3690 is one segment of a long expected string and the initializer continues after this chunk. This chunk is therefore not a syntactically standalone C++ translation unit fragment.

## APIs And Data Defined

- Lines 34-36 declare the test as a C++17 run test requiring IEEE floating-point semantics and a target with at least 32-bit size support.
- Lines 38-45 include the tested API and support headers: `<charconv>`, `<cstring>`, `<limits>`, `<optional>`, `<cfloat>`, and GCC testsuite hooks.
- Lines 49-50 define `inline constexpr` `double_inf` and `double_nan` aliases from `numeric_limits<double>`.
- Lines 52-68 define `double_to_chars_testcase`, the shared testcase record:
  - `double value`
  - `chars_format fmt`
  - `optional<int> precision`
  - `const char* correct`
  - one constructor for shortest/non-precision overloads, storing `nullopt`
  - one constructor for precision overloads, storing an explicit precision integer
- Lines 70-2949 define `inline constexpr double_to_chars_testcase double_to_chars_test_cases[]`. This is the main non-precision test matrix for shortest `to_chars` behavior across `scientific`, `fixed`, `general`, plain `chars_format{}`, and `hex`.
- Lines 2951-3218 define `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_1[]`. This array tests precision-bearing scientific formatting, especially Ryu Printf `D2expTest` cases.
- Lines 3220-3690 begin `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_2[]`, starting the `AllPowersOfTen` scientific-precision sweep from `1e-323` upward. The array continues beyond the chunk.

The range contains roughly 1,927 visible testcase initializer starts, but this count includes nested constructor braces and the final partially visible testcase; exact whole-array testcase counts require later chunks.

## Control Flow

There is no executable test loop in this range. The visible code is compile-time data definition plus constructors used to populate that data.

The implicit control flow established by this chunk is:

1. Static initialization creates constexpr testcase arrays using `double_to_chars_testcase` constructors.
2. For entries without `precision`, the later harness will call the `to_chars(first, last, value, fmt)` overload.
3. For entries with `precision`, the later harness will call the `to_chars(first, last, value, fmt, precision)` overload.
4. Each entry supplies the exact expected byte sequence in `correct`; later code compares the buffer against that string and also checks the too-small-buffer error path.

The actual `test01()`, iteration over arrays, calls to `std::to_chars`, `VERIFY`, and `main()` are outside this chunk near the end of the file.

## State And Data Effects

- All visible test data is `inline constexpr`, so it is intended as read-only test fixture data with external ODR-friendly semantics for the single translation unit.
- The testcase arrays do not mutate program state.
- The `precision` field encodes overload selection state for the later harness: `nullopt` means shortest overload; an `int` means precision overload.
- Some entries are conditionally compiled under `#if FLT_EVAL_METHOD >= 0 && FLT_EVAL_METHOD <= 1`. These guards avoid decimal-literal double-rounding differences on targets where floating constants may be evaluated in extended precision.
- Several expected strings are split across adjacent string literals, relying on C++ string literal concatenation. This is especially important in the long precision outputs starting around line 2974 and throughout `double_scientific_precision_to_chars_test_cases_2[]`.

## Test Coverage Content

The first array, `double_to_chars_test_cases[]`, covers:

- Special values and sign handling for `0.0`, `-0.0`, infinities, NaNs, and ordinary positive/negative values in scientific, fixed, general, plain, and hex formats.
- Ryu shortest-conversion regression cases from `d2s_test.cc`, including subnormal transition, minimum and maximum finite values, minimum subnormal, trailing zero trimming, large integers, powers of two and ten, and 32-bit chunking.
- Fixed notation behavior for very large integers, including non-Ryu fallback paths and exact long decimal expansions.
- General format switching behavior, explicitly referencing the C formatting rule that chooses fixed or scientific based on exponent and precision.
- Plain shortest overload switching, including tie behavior favoring fixed representation and a GH-331 large-integer fallback regression.
- Known Grisu2/dtoa regression values that must round or shorten correctly.
- Hexfloat corner cases, exponent formatting, hex digit preservation, and trimming.
- Exhaustive anomalous and almost-anomalous shortest-round-trip decimal cases where the shortest round-tripping representation may differ from a simple nearest decimal mental model.

The first scientific precision array, `double_scientific_precision_to_chars_test_cases_1[]`, covers:

- Scientific special values with precision.
- Ryu Printf `D2expTest` basics, zero formatting, min/max finite and subnormal values, min normal, round-to-even behavior, non-round-to-even scenarios, carry propagation, exponent-width formatting, decimal point printing, and a UCRT rounding regression value.
- Negative precision values, with comments stating they request the default six digits of precision.

The second scientific precision array begins an exhaustive powers-of-ten sweep:

- It starts at `1e-323` with very high requested precisions around 749 digits.
- Each expected result is a full scientific decimal expansion of the actual binary64 value, not just the source decimal literal spelling.
- The visible part reaches the partially shown `1e-275` testcase.

## Dependencies

- Requires C++17 `<charconv>` support for floating-point `std::to_chars`.
- Uses `std::chars_format`, `std::optional`, `std::nullopt`, `std::numeric_limits`, and later `std::to_chars_result`.
- Uses `<cfloat>` only in this chunk for `FLT_EVAL_METHOD` preprocessor decisions.
- Uses `<cstring>` and `<testsuite_hooks.h>` in the later harness for length calculation, byte comparison, and `VERIFY`.
- Depends on GCC DejaGnu directives and libstdc++ testsuite infrastructure to run only on suitable targets.
- Test vectors are sourced from MSVC STL tests, Ulf Adams/Ryu tests, and Ryu Printf cases, as documented by comments.

## Risks And Invariants

- The expected strings are exact conformance data. Any digit, sign, exponent zero-padding, decimal point, or case change can turn a passing implementation into a reported failure or mask a real regression.
- The chunk relies on precise binary64 values. Rewriting hexadecimal floating literals as decimal literals, or vice versa, can change the tested value unless exact equivalence is proven.
- `FLT_EVAL_METHOD` guards are target-sensitive. Removing them can make tests fail on platforms where source decimal constants are initialized through extended precision and double rounding.
- The arrays are consumed by name later. Renaming or splitting arrays requires matching changes in `test01()` outside this chunk.
- `char buffer[correct_len]` in the later harness uses exact expected string length; expected strings must not include accidental embedded nulls or missing concatenation segments.
- The final line of this chunk is inside a long string for a testcase that continues after line 3690. Chunk merge logic must preserve the surrounding string-literal concatenation exactly.
- Large decimal expected strings are hard to audit manually and are likely generated or copied from upstream tests; manual edits carry high risk without regenerating or cross-validating outputs.

## Unresolved Cross-Chunk References

- `double_scientific_precision_to_chars_test_cases_2[]` continues after this chunk; its closing brace and remaining powers-of-ten cases are not visible here.
- Later arrays for additional scientific precision, fixed precision, general precision, and hex precision are outside this chunk.
- The execution harness (`test01()`, lambda/loop over testcases, calls to `std::to_chars`, success and too-small-buffer checks, and `main()`) is outside this range.
- The implementation under test is in libstdc++ `<charconv>` sources outside this testsuite file.
- The original generators or upstream source for the copied MSVC/Ryu test vectors are not visible in this chunk.


### chunk_d9638e6dd09d_0002 lines 3691-7031

# Chunk Research: chunk_d9638e6dd09d_0002

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`  
Line range: 3691-7031

## Scope Summary

This chunk is a data-only slice of the libstdc++ `std::to_chars` double tests. It sits inside the file-scope `inline constexpr double_to_chars_testcase` arrays used by `test01()` later in the file, with no local function definitions or executable control flow in the requested range.

The first two lines are the tail of a `1e-275` scientific precision testcase that began before line 3691. The complete testcase entries visible after that cover `chars_format::scientific` with explicit precision for decimal powers from `1e-274` through `1e+308`, then begin the next array of Ryu `D2expTest AllBinaryExponents` scientific precision cases. The requested range ends at the opening line of the `0x1.3c778445a2b30p-958` testcase, whose expected string continues after line 7031.

## APIs and Entry Points

- The chunk contributes initializer rows for `double_to_chars_testcase`, a small aggregate-like struct defined earlier with fields `double value`, `chars_format fmt`, `optional<int> precision`, and `const char* correct`.
- All complete entries in this range use the four-argument constructor shape: `{value, chars_format::scientific, precision, correct}`. This means every complete visible testcase exercises the precision overload of `std::to_chars`.
- The relevant public API under test is `std::to_chars(char*, char*, double, std::chars_format, int)`, selected by the later harness when `precision` contains a value.
- The rows are consumed by `test01()` through `handle_testcases(double_scientific_precision_to_chars_test_cases_2)` and `handle_testcases(double_scientific_precision_to_chars_test_cases_3)`.
- There are 650 testcase openings in the requested line range. All 650 specify `chars_format::scientific` and an explicit precision.

## Data Coverage

- Lines 3691-6396 are inside `double_scientific_precision_to_chars_test_cases_2`, which starts earlier at line 3220. This range completes the high-precision exact-representation table for powers of ten.
- The decimal-power cases visible here cover 274 negative powers, from `1e-274` through `1e-01`, and 309 positive/nonnegative powers, from `1e+00` through `1e+308`.
- Precisions in the decimal-power segment range from `0` to `688`. The negative tiny powers use very large precisions and long expected strings; exact powers `1e+00` through `1e+22` use precision `0`; larger positive powers use precision values that generally track the decimal exponent and exact binary representation length.
- A hex-literal value `0x1.7a2ecc414a03fp+418` appears among the decimal-power rows at line 5561, still as a scientific precision testcase. It is likely included because its binary representation corresponds to a specific large decimal-power exact-output boundary.
- Lines 6398-7031 begin `double_scientific_precision_to_chars_test_cases_3`. The local comments identify this block as `Ryu Printf d2fixed_test.cc D2expTest AllBinaryExponents`, with randomly generated mantissas selected to test every binary exponent.
- The complete hex-literal cases visible in this chunk start at subnormal/minimum-exponent territory (`0x0.63b831e8bd9d7p-1022`) and advance through `0x1.7e58e6c112543p-959`. The next testcase begins at line 7031.

## Control Flow

There is no branching or runtime control flow inside this chunk. Its behavior is declarative:

1. Static initialization builds constexpr arrays of `double_to_chars_testcase`.
2. Later, `test01()` iterates each testcase with structured binding into `value`, `fmt`, `precision`, and `correct`.
3. Because every complete entry here has `precision`, the harness calls `to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.
4. The harness verifies a successful conversion, exact output length, and byte-for-byte equality with `correct`.
5. It then repeats conversion with a one-byte-shorter buffer and verifies `errc::value_too_large` with `ptr` set to the supplied end pointer.

The control-flow impact of this chunk is therefore through test coverage volume and expected-output literals, not through new code paths in this source file.

## State and Data Structures

- The chunk extends global `inline constexpr` testcase arrays. This state is compile-time constant and has static storage duration.
- Each row stores a double literal, the `scientific` format tag, an `optional<int>` precision populated by constructor overload selection, and a pointer to a string literal.
- Expected outputs are often split across adjacent string literals. C++ concatenates these at compile time into a single `const char*` target string.
- String length is significant runtime state for the harness: `strlen(correct)` determines both the success buffer size and the too-small buffer size.
- The chunk has no mutable local state, no dynamic allocation, and no side effects outside increasing the size and coverage of the testcase arrays.

## Dependencies

- Depends on earlier includes for `<charconv>`, `<optional>`, `<cstring>`, `<limits>`, and `<testsuite_hooks.h>`.
- Depends on `using namespace std;` for unqualified `chars_format`, `optional`, and related names.
- Depends on the earlier `double_to_chars_testcase` constructors accepting either no precision or explicit `int precision`; this chunk exclusively uses the explicit-precision path for complete entries.
- Depends on the surrounding array declarations: `double_scientific_precision_to_chars_test_cases_2` begins before this chunk, and `double_scientific_precision_to_chars_test_cases_3` begins inside it.
- Depends on the later test harness in `test01()` for actual execution, comparison, and error-condition validation.
- Depends on target directives at the top of the file requiring C++17, IEEE floats, and a size32plus target, which are important because these literals and expected outputs assume IEEE double semantics and sufficient test binary capacity.

## Risks and Edge Cases

- Boundary slicing risk: the requested range starts inside the `1e-275` expected string and ends at the first line of a testcase whose expected string continues after the range. Any per-chunk consumer must avoid treating this range as a syntactically standalone C++ fragment.
- Expected strings are extremely long exact decimal renderings. A single digit, exponent sign, exponent padding, or missing adjacent string-literal segment changes the expected result while still compiling.
- The test uses `char buffer[correct_len]` with no null terminator and compares via `memcmp`; this intentionally validates exact byte count. It means `correct_len` and `result.ptr - buffer` must agree exactly for every row.
- Precision `0` scientific cases are important edge cases: they expect outputs like `1e+00`, not a decimal point or fractional digits.
- Very small values near subnormal/minimum binary exponents and very large values near `1e+308` stress conversion algorithms for cached powers, rounding, exponent formatting, and buffer length accounting.
- Repeated-looking expected strings for neighboring decimal powers are intentional because different decimal literals can map to related binary double values while differing only in exponent placement. Deduplicating or regenerating these rows mechanically would be risky.
- The `AllBinaryExponents` rows have randomly generated mantissas; their value is broad exponent coverage rather than semantic grouping by source-level decimal value. Reordering or pruning them can reduce coverage of exponent-specific conversion paths.

## Unresolved Cross-Chunk References

- The complete start of `double_scientific_precision_to_chars_test_cases_2`, including the array declaration and earlier decimal-power cases, is outside this chunk.
- The `1e-275` testcase that contributes lines 3691-3692 begins before this chunk.
- The testcase opened at line 7031 continues after this chunk; its expected string and closing brace are not visible here.
- The remainder of `double_scientific_precision_to_chars_test_cases_3` continues after this chunk and is needed to assess the full "every binary exponent" coverage claim.
- The test driver `test01()` and `main()` are far later in the file, outside this chunk, though they define how these rows are executed.
- The actual libstdc++ `to_chars` implementation under test is outside this testsuite source file.


### chunk_04f257ed3a01_0003 lines 7032-9903

# Chunk Research: chunk_04f257ed3a01_0003

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 7032-9903

## Scope

This chunk is a data-only slice inside `double_scientific_precision_to_chars_test_cases_3`, an `inline constexpr double_to_chars_testcase[]` table that starts earlier at line 6398. The table is described by nearby comments as Ryu Printf `d2fixed_test.cc` / `D2expTest AllBinaryExponents` coverage: values test every binary exponent with randomly generated mantissas.

The requested range is not a standalone C++ syntax unit:

- Lines 7032-7039 are the string-body continuation for the test case whose initializer begins at line 7031: `{0x1.3c778445a2b30p-958, chars_format::scientific, 717, ...}`.
- Lines 7040-9897 contain 350 complete `double_to_chars_testcase` initializers.
- Lines 9898-9903 begin another test case, `{0x1.5eb78be3e1518p-607, chars_format::scientific, 473, ...}`, whose final string fragment and closing brace are on line 9904, outside this chunk.

Within the initializer starts visible in this range, all 351 use `chars_format::scientific`. The complete entries in this chunk run from `0x1.d5d886a6af07fp-957` with precision `721` through `0x1.b3209b1f6e28fp-608` with precision `477`. The trailing partial entry starts with exponent `p-607` and precision `473`.

## APIs And Data Model

Each row initializes `double_to_chars_testcase`, defined earlier with these fields:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

The four-argument constructor is used throughout this chunk: `(double value, chars_format fmt, int precision, const char* correct)`. The `precision` integer therefore becomes an engaged `std::optional<int>`.

The `value` field is always a hexadecimal floating literal. The format is always `std::chars_format::scientific` via `using namespace std;`. The `correct` field is a long adjacent string-literal sequence, relying on C++ compile-time concatenation. Each expected output is a scientific decimal representation with a leading digit, decimal point, hundreds of precision digits, and a negative decimal exponent suffix such as `e-288`.

## Control Flow

No control flow is defined in this chunk. The rows are consumed later by `test01()` through `handle_testcases(double_scientific_precision_to_chars_test_cases_3)`.

The later `handle_testcases` lambda iterates by structured binding:

- Computes `correct_len = strlen(correct)`.
- Allocates a stack buffer of exactly `correct_len`.
- Calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)` because `precision` is engaged for these rows.
- Verifies success, exact pointer advancement, and exact byte equality with `memcmp`.
- Repeats with a one-byte-short buffer and verifies `errc::value_too_large` plus the returned pointer at the shortened end.

This chunk therefore contributes precision-specific scientific-format conformance cases for `double` conversion, not independent executable behavior.

## State And Dependencies

The chunk contributes compile-time state to a large constexpr test table. It has no mutable state, no local variables, and no side effects.

Dependencies visible from the surrounding file:

- `<charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<optional>` for `std::optional<int>` in the testcase struct.
- `<cstring>` for `strlen`, `memset`, and `memcmp` in the consumer.
- `<testsuite_hooks.h>` for `VERIFY`.
- C++ adjacent string-literal concatenation for forming each long `correct` value.
- IEEE-754-compatible interpretation of C++ hexadecimal `double` literals, since the expected strings are exact for specific binary floating values.

## Risks

The main risk is data integrity. The expected strings are extremely long and visually repetitive, so a single dropped digit, extra digit, wrong exponent suffix, misplaced decimal point, or accidental split/merge of a string literal would silently change the expected result while still compiling.

The requested chunk boundaries also create review risk. The first visible string belongs to an initializer that starts before the chunk, and the last visible initializer completes after the chunk. Any per-chunk analysis or tooling that counts only `{0x...` lines will miss the leading partial row; any syntax-based parser limited to this range will fail on both boundaries.

The test consumer uses `char buffer[correct_len]`, a variable-length array accepted by GCC as an extension in this testsuite context. Very long expected strings lead to large per-iteration stack objects, though this chunk's rows are still bounded by the literal output lengths and are tested one at a time.

Because these rows use explicit precision with `chars_format::scientific`, they exercise a path where `to_chars` must generate many requested digits rather than shortest-roundtrip output. The values are tiny normal or subnormal-range doubles in this portion, with binary exponents moving from roughly `p-958` through `p-607`; this stresses exponent scaling, rounding, and buffer-size accounting.

## Unresolved Cross-Chunk References

- The initializer header for the first expected string fragment is at line 7031, outside this chunk.
- The trailing initializer that begins at line 9898 closes at line 9904, outside this chunk.
- The enclosing array declaration and explanatory comments are at lines 6398-6401, outside this chunk.
- The array closing brace is much later, outside this chunk.
- The consuming test logic is in `test01()` around lines 56980-57022, outside this chunk.
- Correctness of each expected literal depends on neighboring chunks preserving the exact table order and full string contents across chunk boundaries.


### chunk_b167777ade51_0004 lines 9904-13297

# Chunk Research: chunk_b167777ade51_0004

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 9904-13297

## Scope

This chunk is a middle slice of the generated-looking testcase initializer for `double_scientific_precision_to_chars_test_cases_3`, declared earlier in the same file. The enclosing array is described as Ryu Printf `D2expTest AllBinaryExponents`: values test every binary exponent with randomly generated mantissas.

The visible range contains no standalone functions, macros, classes, loops, or local comments. It contributes `double_to_chars_testcase` entries whose format is consistently `chars_format::scientific`, each with an explicit precision and a long expected decimal scientific-notation string. A quick count over the requested line range finds 900 visible testcase initializer starts, all using `chars_format::scientific`.

The line boundaries split testcase data:

- Line 9904 is the final string fragment of the testcase that begins at line 9898, outside this chunk.
- Line 13297 begins the testcase `{0x1.62c38c686058dp+293, chars_format::scientific, 87, ...}`, whose expected string continues after the chunk.

## APIs And Exports

This chunk defines no API by itself. Its exported surface is indirect through the enclosing `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_3[]`.

Each visible complete testcase uses the `double_to_chars_testcase(double value, chars_format fmt, int precision, const char* correct)` constructor defined near the top of the file. The fields populated by this chunk are:

- `value`: a C++ hexadecimal floating literal, mostly normalized `double` values.
- `fmt`: always `chars_format::scientific`.
- `precision`: an integer precision argument passed to `std::to_chars`.
- `correct`: a string-literal concatenation holding the exact expected output.

The effective consumer is `test01()` near the end of the file. Its `handle_testcases` lambda iterates this array and calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)` because these entries have a precision. It then verifies success, exact output length, byte-for-byte equality with `correct`, and a second failure case using a one-byte-short buffer.

## Control Flow

There is no control flow inside this chunk. Runtime behavior is data-driven by the test harness outside the range.

When `test01()` reaches this array, each row follows the same path:

1. Structured binding extracts `value`, `fmt`, `precision`, and `correct`.
2. `strlen(correct)` determines the exact required output length.
3. A stack `char buffer[1024]` is passed to `std::to_chars` with exactly enough room.
4. The harness expects `errc{}`, a returned pointer equal to `buffer + correct_len`, and `memcmp(buffer, correct, correct_len) == 0`.
5. The harness retries with `buffer + correct_len - 1` and expects `errc::value_too_large` with the pointer at the end of the supplied short range.

The visible data drives scientific-format precision conversion across a long exponent progression. The early visible entries cover very small negative decimal exponents, for example binary exponents around `p-606` and expected outputs around `e-183`. Through the middle of the range, the binary exponents increase toward ordinary small magnitudes. Near the end, the visible rows have positive binary exponents around `p+280` to `p+293`, with expected decimal exponents around `e+84` to `e+88`.

## State And Data

The chunk is immutable compile-time test data. It does not mutate state, allocate memory, perform I/O, or call functions locally.

The main state encoded by each entry is the contract between a precise binary64 input and the exact scientific decimal string expected from `std::to_chars` at the requested precision. The expected strings are split across adjacent string literals for source readability; C++ concatenates them into one `const char*` string value.

The precision values are not uniform. They are high for tiny magnitudes in the first part of the chunk, roughly in the 470-digit range at the start. They decrease as the tested binary exponent increases: sampled entries around binary exponent `p-442` use precisions around 358-361, around `p-314` use the high 260s/low 270s, around `p-97` use roughly 119, and positive-exponent entries near `p+280` use roughly 82-87.

The expected strings exercise several formatting details:

- Very long scientific significands with exact decimal tails derived from binary64 values.
- Negative and positive decimal exponents.
- Multi-line string-literal concatenation, including cases where the exponent suffix is split across two string literals such as `"e-"` followed by `"160"`.
- Shorter expected strings later in the chunk, including some complete testcase rows on one or two source lines.

## Dependencies

This chunk depends on declarations and harness code outside the requested range:

- Standard headers and `using namespace std` provide `std::to_chars`, `std::chars_format`, `std::errc`, `std::optional`, `strlen`, and `memcmp`.
- `double_to_chars_testcase` defines the row shape and converts the integer precision into `optional<int>`.
- `double_scientific_precision_to_chars_test_cases_3[]` begins before this chunk and ends after it.
- `test01()` calls `handle_testcases(double_scientific_precision_to_chars_test_cases_3)`.
- `VERIFY` comes from `<testsuite_hooks.h>` and turns mismatches into testsuite failures.

The data provenance is explicitly tied to the Ryu Printf test corpus noted at the array declaration. Correctness therefore depends on the expected strings matching the Ryu-generated/reference results for the exact binary64 literals and precision values.

## Risks And Edge Cases

Manual edits are high risk. A one-digit change in a long `correct` string, a changed precision, or a mistyped hexadecimal floating literal would still compile but silently alter the conformance expectation.

The first and last requested lines are not independent C++ constructs. Editing this chunk without adjacent context can corrupt the testcase that starts before line 9904 or the testcase that continues after line 13297.

The 1024-byte harness buffer is large enough for the visible expected strings, but the longest early entries in this array are close enough to hundreds of bytes that any future increase in precision should be checked against that fixed buffer.

Because the expected outputs are exact scientific strings, they are sensitive to rounding, exponent formatting, trailing zero behavior, and the semantics of `to_chars` precision for `chars_format::scientific`. These rows are intended to catch implementation drift in those areas.

Hexadecimal floating literals require compiler support for exact binary literal parsing. Any port or mode that changes parsing, `double` width, or `std::to_chars` availability would affect this test outside the local data itself.

## Unresolved Cross-Chunk References

- The declaration of `double_scientific_precision_to_chars_test_cases_3[]`, its provenance comment, and its first entries are before this range.
- The testcase started at line 9898 is only closed at line 9904 inside this chunk.
- The testcase started at line 13297 continues after this chunk.
- The closing brace of the array and later entries for additional binary exponents are outside this range.
- The `test01()` harness and `main()` are much later in the file.
- The actual `std::to_chars` implementation under test is outside this testsuite source file.


### chunk_b2a4c9ab4e11_0005 lines 13298-16916

# Chunk Research: chunk_b2a4c9ab4e11_0005

Source: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 13298-16916

## Scope Notes

This chunk is a middle slice of a very large libstdc++ `std::to_chars` double-formatting testcase file. It contains only compile-time testcase data, not standalone executable logic. The range starts inside a testcase entry: line 13297 contains the opening `{0x1.62c38c686058dp+293, chars_format::scientific, 87,` and line 13298 contains that entry's expected decimal string. The range also ends inside a testcase entry: lines 16908-16917 form the `0x1.fffffffffffffp-980` expected string, but the requested range stops at line 16916 before the final `"295"},` line.

Within the requested lines, there are two relevant array regions:

- The tail of `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_3[]`, declared earlier at line 6398 and closed at line 16474.
- The beginning of `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_4[]`, declared at line 16476 and continuing past this chunk.

## APIs And Data Structures

The visible data entries instantiate `double_to_chars_testcase`, which is defined near the top of the file with these fields:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

Every complete entry visible in this chunk uses `chars_format::scientific` and an explicit integer precision, so each entry selects the precision overload of `std::to_chars`:

```cpp
to_chars(buffer, buffer + correct_len, value, fmt, *precision)
```

The source values are mostly C++ hexadecimal floating literals, such as `0x1.1956cbeae3776p+294` in the `test_cases_3` tail and `0x1.fffffffffffffp-1022` in the `test_cases_4` start. The expected outputs are decimal scientific strings. Many expected strings are split into adjacent C string literals, relying on compile-time literal concatenation.

## Control Flow

There is no local branch, loop, function call, or runtime control flow in this chunk. The control flow is indirect through the file-level test harness:

- `test01()` defines `handle_testcases`.
- `handle_testcases` iterates each testcase array using structured bindings.
- For each testcase, it computes `correct_len = strlen(correct)`, fills a stack buffer of exactly `correct_len`, calls `std::to_chars`, and verifies success, exact output length, and byte-for-byte equality with `correct`.
- It then repeats the call with one byte less of capacity and verifies `errc::value_too_large`.
- `test01()` invokes `handle_testcases(double_scientific_precision_to_chars_test_cases_3)` and `handle_testcases(double_scientific_precision_to_chars_test_cases_4)` at lines 57011-57012.

For this chunk, runtime behavior is therefore entirely data-driven: changing any literal value, precision, format, or expected string changes what the harness checks.

## State

This chunk contributes static program state through `inline constexpr` arrays. The visible portion of `double_scientific_precision_to_chars_test_cases_3` covers high positive binary exponents, beginning in this range at the expected string for `0x1.62c38c686058dp+293`, then complete entries from `0x1.1956cbeae3776p+294` through `0x1.e4ed787bb244bp+1023`. Decimal result exponents increase into the `e+308` maximum-finite-double region.

The visible portion of `double_scientific_precision_to_chars_test_cases_4` starts with a comment explaining its purpose: "Test the maximum mantissa, which generates the most digits for each exponent." Entries begin with `0x0.fffffffffffffp-1022`, then `0x1.fffffffffffffp-1022`, and proceed upward by binary exponent through the partial `0x1.fffffffffffffp-980` entry at the chunk end. These have very large precision values, starting at `766` and decreasing gradually as decimal exponent magnitude shrinks.

An `awk` count over only lines 13298-16916 sees 774 lines containing `chars_format::scientific`, one visible array declaration, and one visible array close. Because the range starts and ends mid-entry, that count is useful as a rough shape indicator rather than a count of complete testcase records.

## Dependencies

The chunk depends on definitions and includes outside the range:

- `<charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<optional>` for `std::optional<int>` in testcase records.
- `<cstring>` for `strlen`, `memset`, and `memcmp` used by the harness.
- `<limits>` and `<cfloat>` are file-level dependencies for other testcase sections.
- `<testsuite_hooks.h>` provides `VERIFY`.
- `using namespace std;` allows unqualified `chars_format`, `optional`, `to_chars`, and `errc`.
- The `double_to_chars_testcase` constructors determine whether entries with an integer precision store `precision` as engaged.

The expected behavior also depends on the target honoring GCC testsuite directives near the file top: C++17 support, IEEE floating point, and a sufficiently large target. These are important because the literals are exact IEEE double boundary values and the buffer-size negative tests assume the standard `to_chars` contract.

## Risks

- Boundary slicing risk: line 13298 is only the expected string for an entry opened at line 13297, and line 16916 is not the end of the entry opened at line 16908. Any merged per-file report must recover the neighboring lines to avoid misclassifying partial entries.
- Literal-concatenation risk: expected strings are spread across many adjacent string literals. Missing or moving one quoted segment silently changes the concatenated expected value while preserving syntactic validity.
- Precision/exponent coupling risk: the integer precision, hexadecimal source literal, and decimal expected string are tightly coupled. A change to any one field can make the testcase fail even if the source still compiles.
- Maximum-length output risk: `test_cases_4` deliberately uses extreme precision values up to the hundreds of digits. This exercises large `to_chars` output lengths and the harness's variable-length stack buffer.
- Portability risk: hexadecimal floating literals and exact expected decimal expansions rely on IEEE binary64 semantics, which the testsuite directive requires but a standalone reuse of this file might not enforce.
- Maintenance risk: the array is generated-looking data with no local helper for validation. Human edits are hard to review by inspection and should be regenerated or mechanically checked when possible.

## Unresolved Cross-Chunk References

- The declaration and comment header for `double_scientific_precision_to_chars_test_cases_3` are outside this chunk at lines 6398-6401. Those lines identify this array as Ryu Printf `d2fixed_test.cc` `D2expTest AllBinaryExponents` data with randomly generated mantissas.
- The testcase entry opened at line 13297 is incomplete in this chunk. The previous chunk owns its source literal, format, and precision.
- The testcase entry opened at line 16908 is incomplete in this chunk. The next chunk owns its closing expected string segment and following entries.
- `double_scientific_precision_to_chars_test_cases_4` continues after line 16916 and is only partially represented here.
- The executable harness at lines 56980-57028 is outside this chunk but is required to understand how these arrays are consumed.


### chunk_96f8280b5d82_0006 lines 16917-19770

# Chunk Research: chunk_96f8280b5d82_0006

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`

Line range: 16917-19770

## Scope

This chunk is a middle slice of the oversized `double.cc` libstdc++ testsuite source. It sits inside the file-scope `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_4[]` initializer, which starts earlier at line 16476. The local content is almost entirely table data: long expected output strings for `std::to_chars` formatting of `double` values in `chars_format::scientific` with explicit precision.

The line range begins inside the final string fragment of the preceding `0x1.fffffffffffffp-980` testcase. The first complete testcase visible in this chunk starts at line 16918 for `0x1.fffffffffffffp-979`. The range ends cleanly at line 19770 with the full expected string for `0x1.fffffffffffffp-638`; the next testcase, `0x1.fffffffffffffp-637`, begins just after this chunk.

## APIs And Data Model

The only API-facing type used in this chunk is `double_to_chars_testcase`, defined earlier in the file with fields:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

Each local initializer uses the constructor form:

```cpp
{0x1.fffffffffffffp-EXP, chars_format::scientific, PRECISION, "EXPECTED"}
```

For these rows, `precision` is always present and `fmt` is always `chars_format::scientific`. The expected strings are represented by adjacent C++ string literals, allowing the compiler to concatenate very long decimal strings at compile time.

The complete testcases in this chunk cover maximum finite significand values with binary exponents from `-979` through `-638`, inclusive. Their requested scientific precisions decrease from `736` at `p-979` to `498` at `p-638`. The expected decimal exponents visible in the output strings progress from about `e-295` through `e-192`.

## Control Flow

There is no executable control flow defined in this chunk. The control flow is provided elsewhere by `test01()`, which calls a local `handle_testcases` lambda for `double_scientific_precision_to_chars_test_cases_4`.

At runtime, each row from this array is consumed as follows:

- Calculate `correct_len` with `strlen(correct)`.
- Allocate a stack buffer sized to the expected output length.
- Call `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.
- Verify successful conversion, exact pointer advancement, and byte-for-byte equality with `correct`.
- Call `std::to_chars` again with one byte less space.
- Verify `errc::value_too_large` and that the returned pointer equals the too-small buffer end.

This means every row in this chunk validates both the successful formatting path and the output-buffer-too-small path for explicit-precision scientific conversion.

## State

The chunk contributes immutable compile-time state only. The array is `inline constexpr`, so it is intended to be defined in the test translation unit without mutable storage or initialization-time side effects.

The semantic state encoded by the rows is a dense sequence of boundary-oriented floating-point fixtures:

- The value always uses the maximum normal significand spelling `0x1.fffffffffffffp-N`.
- The binary exponent advances upward by one per complete row.
- Precision and expected decimal string length generally decrease as the exponent approaches zero.
- Expected decimal strings end with a scientific exponent suffix such as `e-295`, `e-294`, or `e-192`.

No local variables, dynamic allocations, global counters, environment state, or external resources are introduced by this chunk.

## Dependencies

Direct local dependencies visible from the chunk:

- `chars_format::scientific`, from `<charconv>` and `std`.
- Hexadecimal floating-point literals accepted by the C++ compiler.
- Adjacent string-literal concatenation for the long expected output strings.
- The earlier `double_to_chars_testcase` struct and its precision-taking constructor.

Cross-file or test-harness dependencies used when these rows execute:

- `std::to_chars` for floating-point conversion.
- `std::to_chars_result` and `std::errc`.
- `strlen`, `memcmp`, and `memset` from C string utilities.
- `VERIFY` from `testsuite_hooks.h`.
- The surrounding libstdc++ testsuite build mode, which must compile these very large constexpr arrays and run the generated executable.

## Risks

The main risk is fixture integrity. These expected strings are very long and manually embedded across many adjacent string literals, so a one-character typo, missing quote, missing digit, or misplaced exponent suffix would produce a precise but hard-to-audit test failure.

The range boundary is also risky for chunked research or mechanical editing. Line 16917 is not a standalone testcase; it belongs to the `p-980` row started in the previous chunk. A merge process that assumes every chunk starts on an initializer boundary could double-count or misattribute that testcase.

The tests are intentionally memory-sensitive in the harness. The success buffer is exactly `correct_len` bytes, with no spare byte for a null terminator, so the expected string length and `to_chars` pointer arithmetic must match exactly. Very long precision values also exercise large-output paths in the implementation.

Compiler and library behavior around exact rounding is central. The fixtures appear designed for the maximum mantissa, described earlier in the array as generating the most digits for each exponent. Any implementation change in floating-point formatting, rounding, or exponent formatting can break these rows.

## Unresolved Cross-Chunk References

- The array declaration and explanatory comment for `double_scientific_precision_to_chars_test_cases_4` are before this chunk, at lines 16476-16477.
- The `0x1.fffffffffffffp-980` testcase starts before this chunk and only its final string line appears at line 16917.
- The contiguous sequence continues after this chunk with `0x1.fffffffffffffp-637` at line 19771.
- The `double_to_chars_testcase` type, includes, namespace usage, and special value constants are defined near the top of the file.
- The runtime harness that consumes this array is near the end of the file; it invokes `handle_testcases(double_scientific_precision_to_chars_test_cases_4)`.


### chunk_b11f9287d8d4_0007 lines 19771-23127

# Chunk Research: chunk_b11f9287d8d4_0007

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 19771-23127

## Scope

This chunk is a contiguous middle slice of the C++17 libstdc++ `std::to_chars` double tests. It is data-only test input inside `inline constexpr double_to_chars_testcase double_scientific_precision_to_chars_test_cases_4[]`, whose declaration begins earlier at line 16476 and continues after this chunk. The rows in this chunk cover precision-specified `chars_format::scientific` conversions for the binary64 value family `0x1.fffffffffffffp<N>`, the largest significand below the next power of two, across exponents from `-637` through `+152`.

## APIs And Data Contracts

- The visible API surface is the `double_to_chars_testcase` aggregate-like struct used throughout the file. Each visible row uses the constructor shape `{double value, chars_format fmt, int precision, const char* correct}`.
- Every row sets `fmt` to `chars_format::scientific`, so the eventual tested overload is `std::to_chars(char*, char*, double, chars_format, int)`.
- The `precision` field is explicit for every row and represents the number of digits after the decimal point in scientific formatting. In this chunk it generally decreases as the binary exponent increases because fewer fractional decimal digits are required to print the exact decimal value at this precision regime.
- The `correct` field is a decimal scientific string literal, often split across adjacent string literals for readability. C++ literal concatenation makes each multi-line expected value one `const char*` string.
- The first visible row is:
  - value `0x1.fffffffffffffp-637`
  - format `chars_format::scientific`
  - precision `497`
  - expected exponent suffix `e-192`
- The last visible row is:
  - value `0x1.fffffffffffffp+152`
  - format `chars_format::scientific`
  - precision `46`
  - expected string `1.1417981541647677780815687527366559594358767616e+46`

## Control Flow

No executable control flow is defined inside this chunk. The chunk contributes entries to a global `inline constexpr` array. The file-level consumer, visible later in `test01()`, passes `double_scientific_precision_to_chars_test_cases_4` to `handle_testcases`.

For each row, `handle_testcases`:

1. Computes `correct_len = strlen(correct)`.
2. Creates a stack buffer of exactly `correct_len` bytes and clears it.
3. Calls the precision overload because `precision` is present.
4. Verifies `result.ec == errc{}`.
5. Verifies `result.ptr - buffer == correct_len`.
6. Verifies the emitted bytes match `correct` with `memcmp`.
7. Calls `to_chars` again with a buffer one byte too short.
8. Verifies `errc::value_too_large` and that `ptr` equals the supplied short end pointer.

The chunk therefore indirectly tests both exact scientific formatting and the no-partial-write success/failure boundary for each expected output length.

## State And Invariants

- State is immutable compile-time data. There are no assignments, mutation, loops, functions, or local variables in the requested range.
- The rows are ordered by increasing binary exponent for the fixed significand `0x1.fffffffffffffp`.
- Adjacent rows generally double the numeric value. This causes predictable decimal mantissa/exponent transitions, for example the leading decimal digit cycles from roughly `1.x` through `9.x` before the decimal exponent increments.
- Expected strings preserve exact decimal spellings for precision-specified output, including very long mantissas for negative binary exponents and compact strings for positive exponents.
- Exponent suffix formatting uses signs and at least two exponent digits where required by `to_chars` scientific formatting, for example `e-192`, `e-09`, and `e+46`.
- The row count in this chunk is high enough that compile-time object size, source size, and test runtime are material concerns, but each individual row has the same simple schema.

## Dependencies

- Depends on earlier file definitions:
  - `#include <charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
  - `#include <optional>` for the `precision` field in `double_to_chars_testcase`.
  - `double_to_chars_testcase` constructors, defined near the top of the file.
  - The enclosing array `double_scientific_precision_to_chars_test_cases_4[]`, opened before this chunk.
- Depends on later file code:
  - `test01()` and its `handle_testcases` lambda consume this array.
  - `VERIFY` from `<testsuite_hooks.h>` enforces test assertions.
- Depends on C++17 and the GCC testsuite directives at the top of the file:
  - `dg-do run { target c++17 }`
  - `dg-require-effective-target ieee_floats`
  - `dg-require-effective-target size32plus`
- Depends on compiler support for hexadecimal floating literals such as `0x1.fffffffffffffp-637`.

## Risks And Edge Cases

- The chunk stresses very long precision formatting for subnormal-scale and tiny normal-scale decimal outputs. A one-digit mismatch in a long expected literal will fail exact `memcmp` comparison.
- The string literals are manually split across many physical lines. Missing quotes, missing concatenation boundaries, or accidental digit edits would still compile in some cases but alter the expected output.
- The stack buffer in the consumer is sized from `strlen(correct)`, so the longest rows here directly affect per-iteration stack allocation. The file requires `size32plus`, which reduces risk on targets with very small address spaces.
- The value family `0x1.fffffffffffffp<N>` lies immediately below powers of two. These cases are sensitive to conversion algorithms' rounding, carry propagation, decimal exponent selection, and precision handling.
- Because `precision` is supplied, these are not shortest-round-trip tests. They verify exact precision-controlled scientific output, so implementation changes that are correct for shortest formatting can still regress these rows.
- Positive-exponent rows near the end are shorter but test integer-like exact powers just below `2^(N+1)`, where decimal formatting can expose carry and large-integer digit-generation issues.

## Unresolved Cross-Chunk References

- The beginning of `double_scientific_precision_to_chars_test_cases_4[]` is outside this chunk. Earlier chunks define the array declaration and earlier entries for the same `0x1.fffffffffffffp<N>` scientific-precision sequence.
- This chunk starts mid-sequence at line 19771. The immediately preceding rows for exponents `-649` through `-638` are outside the requested range and are needed to verify full continuity from the array start.
- This chunk ends at exponent `+152`, but the array continues after line 23127 with `+153` and higher exponent rows. Later chunks are needed to understand the rest of the sequence and the array terminator.
- The consumer loop and `main()` are outside this chunk. This report infers runtime behavior from later file context, not from code inside the requested line range itself.


### chunk_3dd920163e7e_0008 lines 23128-26874

# Chunk Research: chunk_3dd920163e7e_0008

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`  
Line range: 23128-26874

## Scope

This chunk is a data-only slice of the C++17 `std::to_chars` double tests. It starts in the middle of `double_scientific_precision_to_chars_test_cases_4[]`, closes that table, defines the whole `double_fixed_precision_to_chars_test_cases_1[]` table, and starts `double_fixed_precision_to_chars_test_cases_2[]`.

No function bodies, loops, branches, or new type definitions are introduced inside the requested range. The executable behavior is supplied later by `test01()`, which iterates these arrays and compares `std::to_chars` output against each literal `correct` string.

## APIs And Data Contract

The visible tables use the file-local `double_to_chars_testcase` aggregate:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

Every visible initializer uses the precision-bearing constructor form `{value, fmt, precision, correct}`. The format is either `chars_format::scientific` or `chars_format::fixed`.

Visible data contributions:

- Lines 23128-26569 continue and close `double_scientific_precision_to_chars_test_cases_4[]`. This range tests `0x1.fffffffffffffp+153` through `0x1.fffffffffffffp+1023` with `chars_format::scientific`. The precision generally tracks the decimal exponent width needed to print the maximum significand with many exact digits, ending at the maximum finite double with precision `308`.
- Lines 26571-26820 define all of `double_fixed_precision_to_chars_test_cases_1[]`. This table covers fixed-format precision cases for zero, signed zero, infinities, NaNs, ordinary signed decimals, minimum/maximum finite and subnormal boundary values, ties-to-even, non-tie rounding, integer carry propagation, varying precision, negative precision fallback behavior, and a small regression case.
- Lines 26822-26874 begin `double_fixed_precision_to_chars_test_cases_2[]`. The visible portion starts the Ryu `D2fixedTest AllPowersOfTen` series and contains complete fixed-format cases for `1e-323`, `1e-322`, and `1e-321`, plus the first part of the `1e-320` case.

The correctness contract is positional and literal. The test harness later computes `strlen(correct)`, calls `to_chars` into a buffer of exactly that length, verifies success and exact byte equality, then retries with one fewer byte and expects `errc::value_too_large`.

## Control Flow

There is no local control flow in this chunk. Runtime control flow reaches this data from the later `test01()` function:

1. `main()` calls `test01()`.
2. `test01()` defines `handle_testcases`, a generic lambda over testcase arrays.
3. The lambda destructures each testcase into `value`, `fmt`, `precision`, and `correct`.
4. If `precision` is engaged, it calls `to_chars(buffer, buffer + correct_len, value, fmt, *precision)`; otherwise it calls the overload without precision.
5. It verifies successful conversion, exact pointer advancement, and `memcmp` equality with `correct`.
6. It repeats with a buffer that is one byte too small and verifies `errc::value_too_large`.
7. `test01()` calls the lambda on `double_scientific_precision_to_chars_test_cases_4`, `double_fixed_precision_to_chars_test_cases_1`, and `double_fixed_precision_to_chars_test_cases_2` among the other file-level tables.

For this chunk, all visible cases use an engaged precision, so the precision overload of `std::to_chars` is the relevant API path.

## State And Semantics

The chunk is immutable compile-time test state declared as `inline constexpr` arrays. It has no mutable runtime state of its own.

The scientific portion stresses exact formatting of the largest binary significand, `0x1.fffffffffffffp`, across high positive binary exponents. It verifies decimal digit generation, exponent formatting, long mantissa output, and the maximum finite double case.

The fixed table switches semantic focus from scientific exponent output to fixed decimal rounding. It covers:

- Special spellings: `0.0000`, `-0.0000`, `inf`, `-inf`, `nan`, and `-nan` under fixed format with precision.
- Boundary magnitude output: minimum subnormal at precision `1074`, maximum finite double at precision `0`, max subnormal, and min normal.
- Rounding mode expectations: halfway values such as `0.125`, `0.375`, `2.5`, `3.5`, `9.5`, and `10.5` show ties-to-even behavior.
- Non-halfway cases close to ties, including comments explaining why decimal values near `0.75` and `0.25` round away from the exact-tie result.
- Carry propagation across fractional and integer digits, such as `0.9999` to `1.000`, `9.99` to `10.0`, and `299.9` to `300`.
- Precision sweep for `1729.142857142857` from precision `47` down to `0`, plus negative precisions `-1`, `-2`, and `-3`, which the comments expect to request 6 digits after the decimal point.
- Very small fixed outputs that round to zero, including `0.004`, `0.4`, `0.5`, and `7.018232e-82`.

The opening of `double_fixed_precision_to_chars_test_cases_2[]` continues fixed-format stress testing with powers of ten at the lower end of the double range. These entries have very large precisions around `1071`-`1073` and long decimal strings beginning with `0.` followed by hundreds of zeros.

## Dependencies

Visible and cross-chunk dependencies include:

- `<charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<optional>` for the `optional<int>` precision field.
- `<cstring>` for `strlen`, `memset`, and `memcmp` in the harness.
- `<limits>` for `double_inf` and `double_nan`, both defined before this chunk and used in `double_fixed_precision_to_chars_test_cases_1[]`.
- `<testsuite_hooks.h>` for the `VERIFY` macro used by the harness.
- GCC test directives at the top of the file require C++17, IEEE floating point, and a size32plus target.
- The test data cites Ryu Printf test groups such as `d2fixed_test.cc D2fixedTest Basic`, `Zero`, `MinMax`, `RoundToEven`, `RoundToEvenInteger`, `NonRoundToEvenScenarios`, `VaryingPrecision`, `Carrying`, `RoundingResultZero`, `Regression`, and `AllPowersOfTen`.

## Risks And Edge Cases

- The chunk begins inside `double_scientific_precision_to_chars_test_cases_4[]`; its declaration and early cases are outside this range. The first visible initializer is not a standalone syntactic unit for the table.
- The chunk ends inside the string literal for the `1e-320` testcase in `double_fixed_precision_to_chars_test_cases_2[]`. Lines after 26874 are required to complete that logical initializer.
- The long expected strings are manually embedded as adjacent string literals. Any missing digit, extra digit, changed split, or mistaken exponent text changes the test oracle.
- Very large fixed precisions such as `1074` and long scientific precisions such as `308` make the tests sensitive to buffer sizing and compile-time string literal integrity.
- Negative precision cases rely on implementation/test semantics visible only through the surrounding harness and library under test; they are intentionally unusual for `to_chars` precision handling.
- Special values under fixed format deliberately ignore the numeric precision in their spelling (`inf`, `nan`). A formatter that applies precision logic before special-case handling would fail these entries.
- Signed zero is explicitly distinguished from positive zero in fixed output.

## Unresolved Cross-Chunk References

- The start of `double_scientific_precision_to_chars_test_cases_4[]` is before this chunk at line 16476, including its comment explaining that it tests the maximum mantissa.
- The preceding chunk contains the scientific cases up to `0x1.fffffffffffffp+152`; this chunk resumes at exponent `+153`.
- The `1e-320` fixed testcase started at line 26864 continues after line 26874, and the rest of `double_fixed_precision_to_chars_test_cases_2[]` continues into later chunks.
- The `double_to_chars_testcase` type, `double_inf`, and `double_nan` definitions are before this chunk.
- The consumer harness `test01()` and `main()` are much later in the file, around lines 56980-57028.
- The implementation under test, `std::to_chars` for `double`, is in libstdc++ library code outside this testcase file.


### chunk_81a60725563e_0009 lines 26875-29928

# Chunk Research: chunk_81a60725563e_0009

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 26875-29928

## Scope

This chunk is a middle slice of the oversized `double.cc` testsuite file. It contains fixed-format `double_to_chars_testcase` aggregate entries for `std::to_chars` with `chars_format::fixed` and explicit precision. The visible entries are part of `double_fixed_precision_to_chars_test_cases_2`, the all-powers-of-ten fixed precision table that begins before this chunk and ends after it.

The chunk starts inside the expected output string for the `1e-320` testcase and ends inside the expected output string for the `1e+227` testcase. Complete visible testcase coverage runs from `1e-319` through `1e+226`, with boundary fragments for `1e-320` and `1e+227`.

## APIs And Data Shape

- The chunk contributes only compile-time testcase data; it does not define functions, classes, or macros.
- Each complete entry has the shape `{ double value, chars_format::fixed, int precision, const char* correct }`.
- The entries rely on the earlier `double_to_chars_testcase` constructor that stores `value`, `fmt`, an engaged `optional<int> precision`, and the expected output string.
- `chars_format::fixed` is used for every entry in the chunk.
- Negative powers of ten use very large precision values, often in the hundreds or above 1000, to assert the exact fixed decimal expansion of tiny binary64 values.
- Positive powers of ten use precision `0`, meaning the expected fixed output has no fractional digits but still goes through the precision overload because the optional is engaged.
- Expected strings are represented as adjacent C++ string literals. The compiler concatenates these into one `const char*` per testcase.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied later by `test01()`, which iterates over `double_fixed_precision_to_chars_test_cases_2` through `handle_testcases`.

For each testcase, the later harness:

- Computes `correct_len` with `strlen(correct)`.
- Allocates a stack buffer of exactly `correct_len` bytes.
- Calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)` when `precision` is engaged.
- Verifies success, exact pointer advancement, and byte-for-byte equality with `correct`.
- Repeats with one byte less capacity and verifies `errc::value_too_large`.

Because all entries in this chunk include an explicit precision argument, all of them should take the precision overload in the harness, including precision `0` cases.

## State And Invariants

- The data is static compile-time state in an `inline constexpr` testcase array.
- The visible sequence is monotonic in decimal exponent: tiny values increase from around `1e-319` toward `1e-1`, then `1e+0` upward through the visible positive exponent range.
- For negative exponents, expected strings begin with `"0."` followed by many leading zeroes and exact trailing digits for the binary64 value.
- Around `1e+0` through `1e+22`, many fixed outputs are exact decimal powers of ten. From roughly `1e+23` onward, expected outputs expose binary64 representation error and are not simple decimal powers.
- Precision values for negative powers generally match the number of significant fractional digits required by the fixed-format exact output. Positive powers use precision `0`.
- No null terminator is required in the test buffer; the harness compares exactly `correct_len` bytes.

## Dependencies

- Depends on declarations outside this chunk: `double_to_chars_testcase`, `std::chars_format`, `std::optional`, and the array declaration for `double_fixed_precision_to_chars_test_cases_2`.
- Depends on `<charconv>` behavior for `std::to_chars` fixed-format double conversion.
- Depends on the test harness and `VERIFY` macro from later code and libstdc++ testsuite support.
- The expected values appear to derive from Ryu printf fixed-format tests, as indicated by the array comments immediately before the chunk.

## Risks

- Boundary risk: this chunk begins and ends inside string literal/testcase entries, so chunk-local parsing cannot validate the first and last visible testcases without adjacent chunks.
- Exactness risk: the very long expected strings are manually embedded oracle data; a single digit, missing quote, or misplaced adjacent string literal would silently change the expected result or fail compilation.
- Harness risk: the later buffer is variable-length and exactly `correct_len`; these huge expected outputs create large stack allocations per iteration, though one testcase at a time.
- Semantic risk: precision `0` is meaningful and must remain an engaged optional. Any refactor that treats `0` as "no precision" would change the overload under test for all positive exponent entries in this chunk.
- Portability risk: these tests assume IEEE-754 binary64 `double` behavior and exact libstdc++ formatting semantics.
- Maintenance risk: generated-looking fixed expansions are difficult to review by eye, especially for subnormal and high-magnitude values.

## Unresolved Cross-Chunk References

- The array declaration and comment naming this as the Ryu `D2fixedTest AllPowersOfTen` set are before line 26875.
- The `1e-320` testcase starts before this chunk, so its full value/precision/header are not visible here.
- The `1e+227` testcase continues after line 29928, so its full expected output is not visible here.
- The `double_fixed_precision_to_chars_test_cases_2` array terminator is after this chunk at line 30255.
- The consuming harness, including overload selection and `VERIFY` checks, is much later around lines 56980-57017.


### chunk_43c5f55ed6d7_0010 lines 29929-32639

# Chunk Research: chunk_43c5f55ed6d7_0010

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 29929-32639

## Scope

This chunk is a data-only slice of the C++17 libstdc++ `std::to_chars` double tests. It starts inside the expected-output string for the `{1e+227, chars_format::fixed, 0, ...}` testcase in `double_fixed_precision_to_chars_test_cases_2[]`, includes the end of that table, and then enters `double_fixed_precision_to_chars_test_cases_3[]`.

The visible content covers fixed-format, precision-specified double conversions:

- Tail of `double_fixed_precision_to_chars_test_cases_2[]`: large positive decimal powers from the partial `1e+227` entry through `1e+308`, all using `chars_format::fixed` with precision `0`.
- Start of `double_fixed_precision_to_chars_test_cases_3[]`: Ryu `d2fixed_test.cc` "AllBinaryExponents" cases, beginning with very small/subnormal hexadecimal floating literals from `0x0.63b831e8bd9d7p-1022` through a partially visible `0x1.7342806f62711p-820`, all using `chars_format::fixed` with explicit precisions around `1074` down to `872`.

The chunk contains no executable statements or function definitions.

## APIs And Data Defined

- The data type is `double_to_chars_testcase`, declared earlier in the file with fields:
  - `double value`
  - `chars_format fmt`
  - `optional<int> precision`
  - `const char* correct`
- Each complete entry in this range uses the constructor shape `double_to_chars_testcase(double, chars_format, int, const char*)`.
- `double_fixed_precision_to_chars_test_cases_2[]` is closed at line 30255. This chunk contributes the final string fragments for `1e+227` plus 81 complete entries for `1e+228` through `1e+308`.
- `double_fixed_precision_to_chars_test_cases_3[]` is declared at line 30257. This chunk contains its introductory comments and 204 visible initializer starts, from line 30261 through line 32632. The final visible entry continues after the requested range.
- All visible testcases use `chars_format::fixed`; no scientific, general, or hex-format `to_chars` tests are introduced in this chunk.
- Expected outputs are stored as adjacent C string literals. The compiler concatenates them into a single `const char*` per testcase.

## Control Flow

There is no local control flow in the requested range. Runtime behavior is provided later by `test01()`:

1. A generic `handle_testcases` lambda iterates over each constexpr testcase array.
2. For entries with `precision`, it calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.
3. It verifies success, exact pointer advancement, and byte-for-byte equality with `correct`.
4. It repeats the same conversion into a buffer one byte too small and verifies `errc::value_too_large` with the returned pointer at the end of the short buffer.
5. `double_fixed_precision_to_chars_test_cases_2[]` and `double_fixed_precision_to_chars_test_cases_3[]` are both passed to that lambda.

For this chunk, the effective tested path is therefore fixed-format double-to-decimal formatting with explicit precision, plus the too-small-buffer error path for the same inputs.

## State And Data Effects

- The arrays are `inline constexpr`, so the chunk contributes compile-time constant test data with external inline-variable semantics suitable for this single translation unit.
- The chunk mutates no state directly.
- At test runtime, these constants drive stack buffer sizes via `strlen(correct)`, stack buffer initialization with `memset`, and comparison length for `memcmp`.
- The `precision` field is always engaged for visible complete entries, so the no-precision `to_chars` overload is not exercised by this chunk's cases.
- The expected strings encode the exact decimal expansion or rounded fixed result required for each binary64 input and precision.

## Dependencies

- Standard/library dependencies declared earlier: `<charconv>` for `std::to_chars`, `std::chars_format`, `std::to_chars_result`, and `std::errc`; `<optional>` for `std::optional<int>`; `<cstring>` for `strlen`, `memset`, and `memcmp`; `<limits>` and `<cfloat>` for other testcase regions.
- Test dependency: `<testsuite_hooks.h>` supplies `VERIFY`.
- Language/runtime requirements from file directives: C++17, IEEE floating-point support, and a 32-bit-or-larger target.
- The decimal expectations are imported from the broader MSVC STL/Ryu testcase corpus; the `double_fixed_precision_to_chars_test_cases_3[]` comments specifically identify Ryu Printf `d2fixed_test.cc` `D2fixedTest AllBinaryExponents`.

## Risks And Invariants

- Both chunk boundaries are syntactically incomplete. Line 29929 is inside the string literal sequence for the testcase that begins at line 29927, and line 32639 is inside the string literal sequence for the testcase that begins at line 32632.
- Positional integrity matters. Removing or inserting a comma, brace, or string literal fragment can corrupt the surrounding array initializer and shift later test coverage.
- Adjacent string literal concatenation is intentional. Formatting tools must not insert separators that break concatenation, and manual edits must preserve all digit fragments in order.
- Expected decimal strings are extremely long, especially for `fixed` precision near 1000 decimal places. A single digit error changes the byte-for-byte `memcmp` result.
- The chunk exercises edge values that are easy to mishandle: maximum finite-scale decimal powers near `1e+308`, subnormal/near-minimum binary64 values, very large requested fixed precisions, and buffer-size failure behavior.
- The exact stack buffer size is `correct_len`; there is no null terminator included in the verification buffer. This is intentional because `to_chars` does not write a terminator, but it means expected lengths must remain exact.
- Portability depends on hexadecimal floating literals and IEEE binary64 semantics matching the testcase assumptions.

## Unresolved Cross-Chunk References

- The beginning of `double_fixed_precision_to_chars_test_cases_2[]` is before this range, including its declaration and earlier fixed-precision cases.
- The testcase `{1e+227, chars_format::fixed, 0, ...}` begins before the requested range.
- `double_fixed_precision_to_chars_test_cases_3[]` continues after line 32639 through later binary-exponent cases.
- The struct declaration, includes, `using namespace std`, and helper constants are earlier in the file.
- The consuming `test01()` function and `main()` are much later in the file.
- Other fixed-precision arrays (`_1`, `_4`) and non-fixed testcase groups are outside this chunk but are part of the same final test executable.


### chunk_75bcd2ca9cf7_0011 lines 32640-35437

# Chunk Research: chunk_75bcd2ca9cf7_0011

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`  
Line range: 32640-35437

## Scope

This chunk is a middle slice of the oversized GCC/libstdc++ `std::to_chars` tests for `double`. The visible code is data-only C++ initializer content inside:

`inline constexpr double_to_chars_testcase double_fixed_precision_to_chars_test_cases_3[]`

The surrounding declaration begins earlier at line 30257. Comments at lines 30258-30260 identify the table as the Ryu Printf `d2fixed_test.cc` `D2fixedTest AllBinaryExponents` set, with randomly generated mantissas intended to cover every binary exponent.

Within this chunk, the complete entries run from line 32643 through line 35430. Lines 32640-32642 are only the tail of the previous testcase, and lines 35431-35437 are only the start of the next testcase.

## APIs And Data Shape

The chunk populates `double_to_chars_testcase`, declared near the top of the file with these fields:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

Every complete testcase in this chunk uses the four-argument constructor form:

`{hex-double-literal, chars_format::fixed, precision, expected-decimal-string}`

The API under test is not called in this chunk. The table is later consumed by `test01()`, whose generic `handle_testcases` lambda iterates over each testcase and calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)` whenever `precision` is present.

## Testcase Content

The complete visible testcase sequence contains 300 fixed-format precision cases. It starts at:

- line 32643: `0x1.a34800bb3cdccp-819`, `chars_format::fixed`, precision `869`

and ends at:

- line 35423: `0x1.8664d335d8f63p-520`, `chars_format::fixed`, precision `572`

The sequence walks upward through binary exponents from roughly `p-819` through `p-520`. Most values are normalized hexadecimal floating literals with a randomized significand. The expected strings are exact fixed decimal renderings beginning with `0.` and many leading zeroes, followed by long decimal expansions ending in powers-of-two-derived tails such as `...15625`, `...3125`, or `...625`.

Precision values generally decrease as the binary exponent increases, because fewer fractional decimal places are needed to expose the exact fixed representation at larger magnitudes. In this range they move from the high 860s down to the low 570s.

## Control Flow

There is no executable control flow in the chunk itself; it is a contiguous initializer-list segment. The runtime flow involving this data is outside the chunk:

1. `main()` calls `test01()`.
2. `test01()` calls `handle_testcases(double_fixed_precision_to_chars_test_cases_3)`.
3. For each entry, `correct_len = strlen(correct)` determines the exact expected output length.
4. A stack buffer of `correct_len` bytes is zeroed.
5. `std::to_chars` is called with the exact-size output range and fixed precision.
6. The test verifies success, pointer advancement by `correct_len`, and byte-for-byte equality with `correct`.
7. The same conversion is retried with one byte less capacity and must return `errc::value_too_large` with `ptr` at the end of the short buffer.

The long strings in this chunk therefore affect both correctness of decimal digit generation and error-path buffer sizing.

## State And Invariants

The visible state is immutable compile-time test data:

- The array is `inline constexpr`, so entries are compile-time constants and shared across translation units if included, though this is a standalone testsuite source.
- Each `correct` value is a concatenation of adjacent string literals, relying on C++ literal concatenation.
- The `precision` integer is required for all entries in this chunk; none use `nullopt`.
- The decimal string length is not stored separately. It is computed at runtime with `strlen(correct)`.

Important local invariants:

- The expected string must exactly match the decimal output for the hex literal at the stated fixed precision.
- The precision and expected string must agree: too few or too many fractional digits changes both the success comparison and the short-buffer failure expectation.
- Each initializer must stay syntactically aligned with the containing array; missing commas, quote breaks, or braces in any chunk break the whole file.

## Dependencies

Visible dependencies from this chunk and its consumers:

- `<charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<cstring>` for `strlen`, `memset`, and `memcmp` in the later test driver.
- `<optional>` for `optional<int>` precision storage in `double_to_chars_testcase`.
- `<testsuite_hooks.h>` for `VERIFY`.
- Target constraints at file top require C++17, IEEE floating point, and at least 32-bit size support.

The data also depends conceptually on the Ryu/MSVC STL expected-output corpus used to generate these exact decimal strings.

## Risks

- The chunk boundaries split testcases. Lines 32640-32642 and 35431-35437 are not independently meaningful and must be merged with adjacent chunks for whole-file analysis.
- The table is highly sensitive to transcription errors. A one-digit edit in any expected string can either create a false regression or mask a real conversion bug if regenerated incorrectly.
- Some expected strings are hundreds of characters long, so manual review by visual inspection is unreliable.
- These cases exercise very small positive finite doubles in fixed format. They stress leading-zero generation, exact rounding at high precision, and buffer-size accounting.
- The exact-size stack buffer in `test01()` depends on `correct_len`; unusually long strings increase stack use, though this testsuite already assumes large generated literals and `size32plus`.
- This chunk contains only positive values and fixed formatting. It does not by itself cover sign handling, scientific/general/hex formatting, NaN/Inf handling, or non-precision overload behavior.

## Unresolved Cross-Chunk References

- The containing array declaration and header comment are before this chunk, starting at line 30257.
- The testcase that begins at line 32632 is only completed at lines 32640-32642 in this chunk; its value and precision are outside this chunk.
- The testcase that starts at line 35431 continues after line 35437; its expected string and closing initializer are outside this chunk.
- The end of `double_fixed_precision_to_chars_test_cases_3[]` is outside this chunk, before line 41042 where the next fixed-precision table starts.
- The runtime consumer `test01()` and `main()` are outside this chunk at lines 56981-57028.


### chunk_9cf515e380dc_0012 lines 35438-38768

# Chunk Research: chunk_9cf515e380dc_0012

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`  
Line range: 35438-38768

## Scope

This chunk is a contiguous slice of the `inline constexpr double_to_chars_testcase double_fixed_precision_to_chars_test_cases_3[]` initializer. The owning array starts at line 30257 and is documented there as Ryu printf `d2fixed_test.cc` `D2fixedTest AllBinaryExponents`: it tests every binary exponent with randomly generated mantissas. The requested slice starts in the final string-fragment line of a prior testcase and then contains complete fixed-format precision testcases from about `0x1.2bc49fa39fb10p-518` through `0x1.37e20c15e4800p+375`.

## APIs And Data Structures

The visible records are `double_to_chars_testcase` aggregate/constructor initializers with four logical fields:

- `double value`: a C++ hexadecimal floating literal, covering very small negative binary exponents, crossing values below and above 1, and growing into very large positive exponents.
- `chars_format fmt`: always `chars_format::fixed` in this chunk.
- `optional<int> precision`: supplied as an integer precision argument. It decreases from the high hundreds for tiny magnitudes to `0` for large integral fixed outputs.
- `const char* correct`: the exact expected output from `std::to_chars` in fixed mode, represented as adjacent C string literals.

The only directly visible API dependency in the chunk is `std::chars_format::fixed`; the actual `std::to_chars` invocation and `VERIFY` checks are outside this range in `test01()`.

## Control Flow

There is no executable control flow inside this line range. It is compile-time test data. At runtime, later file-level code passes `double_fixed_precision_to_chars_test_cases_3` to a generic `handle_testcases` lambda, which iterates every record and calls either `to_chars(buffer, end, value, fmt, *precision)` or the overload without precision. Because every visible testcase has a precision value, these rows exercise the fixed-format precision overload.

The harness validates two paths for each row:

- a buffer exactly as long as the expected string must succeed, advance `result.ptr` to the end, and produce byte-for-byte output equal to `correct`;
- a buffer one byte too short must fail with `errc::value_too_large` and return the truncated end pointer.

## State And Invariants

The data is immutable `inline constexpr` state. The important local invariants are:

- all complete rows in this chunk use `chars_format::fixed`;
- each expected decimal string must have exactly the number of fractional digits implied by the precision field when the value is below the threshold where fixed precision becomes `0`;
- for positive exponents with precision `0`, the expected string is an exact integral fixed representation with no decimal point;
- many expected strings are split across adjacent literals, relying on C++ compile-time string literal concatenation;
- the first requested line is not a complete record: line 35438 is the last expected-string fragment for the previous testcase.

The exponent sequence visible in this chunk is broadly monotonic upward, moving from about `p-518` to `p+375`. It crosses the subnormal/normal-scale small-output region, the `0.x` fixed-output region, the around-one and moderate integer/fraction region, and then the huge integer region where fixed precision is zero.

## Dependencies

This chunk depends on definitions and includes outside the range:

- `double_to_chars_testcase`, `double_inf`, and `double_nan` are defined near the top of the file.
- `<charconv>` provides `std::to_chars`, `std::to_chars_result`, and `std::chars_format`.
- `<optional>` provides the precision field wrapper used by the testcase type.
- `<cstring>`-style functions used by the harness include `strlen`, `memset`, and `memcmp`.
- `<testsuite_hooks.h>` provides the `VERIFY` macro used by the runtime checks.
- `test01()` later names `double_fixed_precision_to_chars_test_cases_3` explicitly.

The expected outputs are externally derived from the Ryu printf fixed-format test corpus, as stated by comments at the owning array declaration before this chunk.

## Risks

The main risk is maintenance fragility in huge exact decimal literals. A single missing digit, misplaced quote, or changed precision value can silently alter what behavior is tested, and the visual density makes review hard. This is especially high around:

- chunk boundaries, because the slice starts mid-record and the array continues after the requested range;
- adjacent string literal splits, where formatting edits can alter concatenation or accidentally add/remove digits;
- precision transition points, where expected output changes from long `0.` strings with hundreds of fractional digits to precision-zero integer strings;
- very large positive exponent rows, where output strings are split into multiple fragments despite precision being `0`.

Compiler and library portability risk is intentional: the file is testing exact `std::to_chars` behavior for binary64 values, so failures may expose algorithmic differences in rounding, fixed-format digit generation, buffer length accounting, or overflow reporting.

## Unresolved Cross-Chunk References

This chunk is not self-contained. The opening record begins before line 35438, and the owning array begins at line 30257. The array continues after line 38768 through line 41040, so later chunks are needed to describe the remaining positive-exponent fixed precision cases and the closing brace of `double_fixed_precision_to_chars_test_cases_3`.

The runtime meaning of this data depends on `test01()` near the end of the file, which iterates the array and performs success and too-small-buffer assertions. The broader purpose also depends on preceding comments at the array declaration and on neighboring chunks that contain the first and last rows of the same all-binary-exponents dataset.


### chunk_a7374f9d9201_0013 lines 38769-41759

# Chunk Research: chunk_a7374f9d9201_0013

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 38769-41759

## Scope

This chunk is a data-only slice of the `std::to_chars` double tests. It starts in the middle of `double_fixed_precision_to_chars_test_cases_3[]`, completes that array, then begins `double_fixed_precision_to_chars_test_cases_4[]`.

The visible data covers:

- The tail of `double_fixed_precision_to_chars_test_cases_3[]`: fixed-format, explicit-precision test cases for randomly generated mantissas over every binary exponent. This chunk starts at exponent `+376` and continues through the array's final exponent `+1023`.
- The beginning of `double_fixed_precision_to_chars_test_cases_4[]`: fixed-format, explicit-precision test cases for maximum-mantissa values, which generate long decimal expansions. This chunk starts with the maximum subnormal-ish row `0x0.fffffffffffffp-1022`, continues through normal rows `0x1.fffffffffffffp-1022` to `0x1.fffffffffffffp-966`, and ends inside the expected string for `0x1.fffffffffffffp-965`.

## APIs and Data Surface

- No callable API, type, macro, or function body is defined in this line range.
- The chunk contributes rows to `inline constexpr double_to_chars_testcase` arrays declared elsewhere in the same file:
  - `double_fixed_precision_to_chars_test_cases_3[]`, declared at line 30257.
  - `double_fixed_precision_to_chars_test_cases_4[]`, declared at line 41042.
- Each row uses the four-field constructor shape `{ double value, chars_format fmt, int precision, const char* correct }`.
- All visible rows use `chars_format::fixed`, so they exercise `std::to_chars(first, last, value, chars_format::fixed, precision)`.
- Expected outputs are long adjacent string literals. C++ concatenates them at compile time into one expected decimal representation per row.

The data is not exported as a linker-visible API, but it is part of the libstdc++ testsuite contract for validating fixed-format double conversion.

## Control Flow

There is no direct executable control flow in this chunk. The control flow is supplied later by `test01()`:

1. `test01()` calls `handle_testcases(double_fixed_precision_to_chars_test_cases_3)` and then `handle_testcases(double_fixed_precision_to_chars_test_cases_4)`.
2. `handle_testcases` iterates each `double_to_chars_testcase`.
3. For rows with `precision`, which includes every row in this chunk, it calls `std::to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.
4. It verifies success, verifies that the returned pointer advanced exactly `correct_len`, and compares the buffer bytes with `correct`.
5. It repeats the conversion with a buffer one byte too small and verifies `errc::value_too_large` plus the expected returned pointer.

Thus this chunk drives both successful fixed conversion and output-buffer-too-small failure coverage for very large and very tiny decimal strings.

## State and Invariants

- All state is compile-time immutable table data. There is no mutable state, allocation, I/O, or synchronization in this range.
- `double_to_chars_testcase::precision` is populated for every row here, so the precision overload of `std::to_chars` is always selected.
- The `correct` string length is used as the exact destination buffer size in the harness. Any typo in the expected string changes both the comparison target and the expected `result.ptr` distance.
- `double_fixed_precision_to_chars_test_cases_3[]` entries in this chunk are a dense continuation of binary exponents, beginning at `0x1.92565f524e5acp+376` and ending at `0x1.e4ed787bb244bp+1023`.
- `double_fixed_precision_to_chars_test_cases_4[]` intentionally uses the maximum mantissa pattern to stress the longest fixed decimal paths. Precision decreases as binary exponent increases in the early negative-exponent rows, e.g. `1074` near `p-1022` down to `1017` at the chunk's ending `p-965` row.
- The chunk starts cleanly at a row boundary, but it ends inside a string literal for the `0x1.fffffffffffffp-965` row. That row's complete expected value and closing braces are outside this requested range.

## Dependencies

- Depends on headers and names declared earlier in the file: `<charconv>`, `<optional>`, `<cstring>`, `std::chars_format`, `std::to_chars`, `std::to_chars_result`, `std::errc`, and `VERIFY` from `testsuite_hooks.h`.
- Depends on `double_to_chars_testcase`, whose fields are `double value`, `chars_format fmt`, `optional<int> precision`, and `const char* correct`.
- Depends on C++ hexadecimal floating-point literals preserving the exact intended IEEE double values.
- Depends on the compiler's normal adjacent string-literal concatenation for long expected outputs.
- Runtime validation depends on the shared `handle_testcases` lambda near the end of the file, not on any code inside this chunk.

## Risks

- The data is mechanically dense and easy to corrupt. A single missing digit, duplicated digit, or misplaced quote in an expected string can either break compilation or create a false test failure.
- Boundary risk is high at the end of the chunk because line 41759 is only the first string-fragment line for the `0x1.fffffffffffffp-965` case. Correctness of that row cannot be established without the following chunk.
- The array transition at lines 41040-41042 is semantically important. Moving rows across it would change which `handle_testcases` call covers them, even though both arrays are handled by the same harness.
- These rows stress very long fixed-format output. Implementations with off-by-one buffer accounting, incorrect precision handling, or slow decimal generation for extreme exponents are likely to fail here.
- Because expected strings are used to size stack buffers as `char buffer[correct_len]`, unusually long rows also exercise compiler support for variable-length arrays as accepted in this testsuite context.

## Unresolved Cross-Chunk References

- The declaration and earlier rows of `double_fixed_precision_to_chars_test_cases_3[]` are before this chunk, starting at line 30257.
- The first visible row is part of the "Ryu Printf d2fixed_test.cc D2fixedTest AllBinaryExponents" group, but the group comment and lower-exponent rows are before this chunk.
- The `0x1.fffffffffffffp-965` row starts at line 41757 and continues after line 41759; its complete expected string is outside this chunk.
- The remaining rows and closing brace of `double_fixed_precision_to_chars_test_cases_4[]` continue far beyond this range, up to just before `double_general_precision_to_chars_test_cases[]` at line 51841.
- The test harness that consumes these arrays is outside the chunk near lines 56984-57021.


### chunk_1fbb9e1d8b58_0014 lines 41760-44461

# Chunk Research: chunk_1fbb9e1d8b58_0014

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 41760-44461

## Scope

This chunk is a middle segment of the `inline constexpr double_to_chars_testcase double_fixed_precision_to_chars_test_cases_4[]` initializer. The table starts earlier at line 41042 and is later consumed by `test01()` through `handle_testcases(double_fixed_precision_to_chars_test_cases_4)`.

The requested range begins inside the expected-output string for the `0x1.fffffffffffffp-965` case and ends inside the expected-output string for the `0x1.fffffffffffffp-719` case. Fully visible records cover `0x1.fffffffffffffp-964` through `0x1.fffffffffffffp-720`; the chunk also contains the tail of `-965` and the head of `-719`.

## APIs And Data Shape

The visible code uses the `double_to_chars_testcase` aggregate-like class defined near the top of the file:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

Every visible record uses the constructor form:

```c++
{0x1.fffffffffffffp-EXP, chars_format::fixed, PRECISION, "0." "..."}
```

The API under test is `std::to_chars` for `double`, fixed format, with an explicit precision. The expected output strings are exact decimal fixed-format renderings of maximum-normalized-mantissa binary floating-point values. In this chunk the exponent increases from around `-965` to `-719`, while the fixed precision decreases accordingly from `1017` at the chunk entry boundary down to `771` for the `-719` entry start.

The data relies on C++ string-literal concatenation: each `correct` field is split across many adjacent quoted literals. The apparent long decimal strings are one compile-time `const char*` literal per testcase.

## Control Flow

There is no executable control flow inside this chunk. It is compile-time testcase data.

The relevant later control flow is outside the chunk:

1. `main()` calls `test01()`.
2. `test01()` defines `handle_testcases`.
3. `handle_testcases` iterates each testcase with structured binding.
4. For records with `precision` set, it calls:

```c++
to_chars(buffer, buffer + correct_len, value, fmt, *precision)
```

5. It verifies success, exact pointer advancement, and exact byte equality with `correct`.
6. It repeats the conversion with a buffer shortened by one byte and verifies `errc::value_too_large`.

For this chunk, every complete visible testcase has `precision`, so the precision-taking overload is the expected path.

## State And Invariants

The table is immutable program state because it is declared `inline constexpr`. This chunk contributes many static records to the fixed-precision test suite and does not mutate runtime state.

Important invariants visible in the data:

- `fmt` is always `chars_format::fixed`.
- `value` is always `0x1.fffffffffffffp-N` for the visible constructor starts.
- Expected strings always begin with `"0."` for complete visible entries because all values are positive and less than one.
- Precision decreases by one as the binary exponent increases by one. For example, `-964` uses precision `1016`, `-963` uses `1015`, and this pattern continues through `-720` using `772`.
- The decimal payload roughly doubles between adjacent exponent entries after leading zero alignment, matching powers of two with maximum mantissa.
- The expected strings intentionally contain hundreds of leading fractional zeroes and exact trailing decimal digits; these are not abbreviated at runtime.

## Dependencies

Direct dependencies for interpreting this chunk:

- `<charconv>` supplies `std::to_chars`, `std::to_chars_result`, and `std::chars_format`.
- `<optional>` backs the testcase `precision` field.
- `<cstring>` is used later for `strlen`, `memset`, and `memcmp` in the harness.
- `<testsuite_hooks.h>` supplies `VERIFY`.
- The file requires C++17, IEEE floating-point support, and a target with at least 32-bit size support via DejaGnu directives near the file top.

The decimal strings appear to be generated oracle values imported from the MSVC STL/Ryu-related tests mentioned in the file header and comments. This chunk depends on the surrounding initializer syntax before and after the requested range for valid C++ parsing.

## Risks

- The chunk boundaries split string literals/testcase records. Reviewing this range alone cannot validate the complete `-965` or `-719` expected strings.
- A single digit, missing quote, missing comma, or misplaced adjacent string literal would silently change the expected oracle or break compilation.
- These are very large fixed-format outputs. The test stresses buffer sizing, exact decimal generation, and `value_too_large` behavior, but it also increases compile-time source size and makes manual review error-prone.
- Because expected strings are literal oracles, any generator bug used to create them could be copied into the test data. The harness verifies libstdc++ against these literals, not against an independent runtime computation.
- The precision-taking overload is selected by `optional<int>` truthiness. If a record accidentally omitted precision in another chunk, it would use the non-precision overload and test different semantics.

## Unresolved Cross-Chunk References

- The declaration and opening records of `double_fixed_precision_to_chars_test_cases_4[]` are before this chunk, including the explanatory comment that this table tests maximum mantissas.
- The full `0x1.fffffffffffffp-965` record starts before line 41760.
- The full `0x1.fffffffffffffp-719` record finishes after line 44461.
- The remaining entries of `double_fixed_precision_to_chars_test_cases_4[]` continue after this chunk.
- The test harness that consumes this table is outside the chunk near the end of the file.


### chunk_fb8b03156f2d_0015 lines 44462-47381

# Chunk Research: chunk_fb8b03156f2d_0015

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 44462-47381

## Scope

This chunk is a middle slice of the oversized libstdc++ testsuite source for `std::to_chars` on `double`. It sits inside the `inline constexpr double_to_chars_testcase double_fixed_precision_to_chars_test_cases_4[]` initializer, which begins earlier at line 41042 and is consumed later by `test01()`. The visible content is almost entirely table data: fixed-format, precision-specified expected outputs for hexadecimal floating literals of the form `0x1.fffffffffffffp-N`.

The requested boundaries cut through table entries. Line 44462 is the final string fragment and closing brace for the preceding `0x1.fffffffffffffp-719` test case, and line 47381 is inside the expected string for the `0x1.fffffffffffffp-358` case. Complete visible entries begin at `0x1.fffffffffffffp-718` with precision `770` and run through `0x1.fffffffffffffp-359` with precision `411`; the `-358` entry starts but is incomplete within this chunk. Counting the visible entry starts gives 361 case starts, but two boundary cases require adjacent chunks for their full records.

## APIs And Data Structures

The chunk contributes initializer elements to `double_fixed_precision_to_chars_test_cases_4[]`, using the file-level `double_to_chars_testcase` struct. Each complete element follows the four-argument constructor shape:

```c++
{double value, chars_format::fixed, int precision, const char* correct}
```

The API surface under test is not called directly in this chunk. These records are later passed by `test01()` into a lambda that calls either `std::to_chars(first, last, value, fmt, precision)` or the overload without precision depending on whether `precision` is present. Every entry in this chunk has `chars_format::fixed` and an explicit precision, so it targets the precision overload.

The `correct` field is represented as adjacent C++ string literals. This avoids very long physical lines while still producing one compile-time `const char*` string after literal concatenation. The expected strings are fixed decimal renderings beginning with `"0."` and a large number of leading zeroes, followed by the exact decimal expansion rounded/padded to the requested fixed precision.

## Control Flow

There is no executable control flow inside the chunk itself. The control flow dependency is external:

1. Static initialization creates the constexpr array entries at compile time.
2. `test01()` later calls `handle_testcases(double_fixed_precision_to_chars_test_cases_4)`.
3. `handle_testcases` iterates over every record, computes `correct_len = strlen(correct)`, and prepares a buffer exactly that size.
4. For precision-bearing records like these, it calls `to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.
5. It verifies successful conversion, exact pointer advancement, and byte-for-byte equality with `correct`.
6. It repeats the conversion with a one-byte-short buffer and expects `errc::value_too_large` with the result pointer at the supplied end pointer.

This chunk therefore exercises the same two-path validation as the rest of the table: successful exact formatting and correct too-small-buffer failure.

## State And Test Coverage Signals

The state encoded here is a dense sweep over values close to the largest significand below `2.0`, scaled by negative binary exponents. The pattern is monotonic:

- Values are `0x1.fffffffffffffp-718` through at least `0x1.fffffffffffffp-359` in the complete visible range.
- The requested fixed precision decreases by one as the binary exponent increases by one: for example `-718` uses precision `770`, `-717` uses `769`, and `-359` uses `411`.
- Expected outputs remain less than one, so every full output starts with `0.` and uses many leading zeroes before the significant decimal digits.
- The decimal tails commonly end in powers-of-two-derived fractional suffixes such as long runs ending in `...546875`, reflecting exact binary-to-decimal fixed formatting of representable doubles.

This data stresses fixed-format formatting for very small normal or near-subnormal decimal magnitudes, especially long fractional outputs, leading zero handling, exact rounding, output length computation, and the relationship between precision and the number of emitted fractional digits.

## Dependencies

Visible dependencies are inherited from the file:

- `<charconv>` provides `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc` integration.
- `<cstring>` provides `strlen`, `memset`, and `memcmp` used by the downstream harness.
- `<optional>` supports `double_to_chars_testcase::precision`.
- `<limits>` and `<cfloat>` support other parts of the file; this chunk does not directly depend on their symbols.
- `<testsuite_hooks.h>` provides `VERIFY` used by `test01()`.
- The exact behavior depends on libstdc++'s floating `to_chars` implementation and on the compiler parsing the hexadecimal floating literals as IEEE binary64 `double` constants.

No helper functions, macros, or local mutable state are declared in this chunk.

## Risks

The main risk is data integrity rather than algorithmic control flow. A single changed digit, omitted literal segment, wrong precision, or misplaced comma would either produce a compile error or cause a strict `memcmp` failure later in `test01()`. Because the expected strings are hundreds of characters long, review and merge conflicts are error-prone.

The line-range boundaries are also risky for chunk-based research: this chunk starts after the beginning of one case and ends before completing another. Any merged per-file report must avoid treating those boundary fragments as independent complete cases.

The table depends on exact decimal expectations for binary64 values. Port assumptions are mostly handled elsewhere in the file, but this visible subrange has no local `#if` guard. A target whose `double` format or `to_chars` conformance diverges from the assumed IEEE behavior would fail these cases.

These tests allocate `char buffer[correct_len]` in the downstream harness. This chunk contributes very long `correct` strings, so the harness relies on compiler support for variable length arrays or a testsuite dialect/configuration that accepts them. The strings here are large but still bounded test literals.

## Unresolved Cross-Chunk References

- The array declaration for `double_fixed_precision_to_chars_test_cases_4[]` is outside this chunk at line 41042, so the chunk cannot independently name the enclosing initializer without prior context.
- The first visible line belongs to the previous chunk's `0x1.fffffffffffffp-719` case; its value, format, precision, and opening string fragments are not visible here.
- The `0x1.fffffffffffffp-358` case starts at line 47379 but its expected string continues past line 47381, so its full expected output and closing brace are in the next chunk.
- The `double_to_chars_testcase` type and constructors are declared near the top of the file, outside this chunk.
- The `test01()` harness and `main()` invocation are near the end of the file, outside this chunk, but they define how these table entries become executable assertions.


### chunk_77dbe5850a3c_0016 lines 47382-50809

# Chunk Research: chunk_77dbe5850a3c_0016

Source: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 47382-50809

## Scope

This chunk is a contiguous middle slice of `double_fixed_precision_to_chars_test_cases_4[]`, the `std::to_chars` double fixed-precision table introduced earlier in the file. The surrounding comment identifies this table as testing the maximum double mantissa, which generates the most digits for each exponent.

The range is entirely test data. It contains no function definitions, branches, loops, or local mutation. Each visible full entry is a `double_to_chars_testcase` initializer of the form:

```cpp
{0x1.fffffffffffffp<exp>, chars_format::fixed, <precision>, "<expected decimal>"},
```

## APIs And Data Contracts

- Uses the local `double_to_chars_testcase` aggregate-like helper type, whose fields are `double value`, `chars_format fmt`, `optional<int> precision`, and `const char* correct`.
- Uses the `double_to_chars_testcase(double, chars_format, int, const char*)` constructor because every entry in this chunk supplies an explicit precision.
- Uses `std::chars_format::fixed` for every testcase in the chunk.
- The expected output strings are adjacent C++ string literals. The compiler concatenates them into one `const char*` expected decimal representation.
- The chunk contributes to later `std::to_chars` validation through the shared test harness, which calls the precision overload when `precision` is present:
  `to_chars(buffer, buffer + correct_len, value, fmt, *precision)`.

## Covered Test Values

- The chunk starts inside the expected string for the `0x1.fffffffffffffp-358` testcase. That testcase begins before the requested range at line 47379 and has precision `410`.
- The first complete testcase starting inside this chunk is `0x1.fffffffffffffp-357`, with `chars_format::fixed` and precision `409`.
- The range then continues monotonically through maximum-mantissa double literals up to `0x1.fffffffffffffp+766`.
- For negative and small positive exponents, precision decreases as the exponent increases, preserving exact fixed decimal output after the decimal point.
- Around `0x1.fffffffffffffp+52`, precision reaches `0`; from there through the high positive exponent entries, expected fixed output is an integer decimal string with no decimal point.
- The last visible testcase start is `0x1.fffffffffffffp+766`, but its expected string continues past this chunk at line 50810.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied by the later `test01()` harness:

- Iterates over the testcase arrays with structured binding.
- Computes `correct_len = strlen(correct)`.
- Calls `std::to_chars` with an exactly sized buffer and verifies success, pointer advancement, and byte-for-byte equality with `correct`.
- Calls `std::to_chars` again with a one-byte-short buffer and verifies `errc::value_too_large` and the returned pointer.

This chunk therefore affects control flow only by adding entries to the array consumed by that loop.

## State And Invariants

- All data is `inline constexpr`, so this chunk contributes compile-time initialized read-only test data.
- Entry order is significant for human review and generation consistency: exponent values increase by one each testcase.
- Precision is part of the expected behavior being tested, not metadata. Changing a precision changes which `to_chars` overload result is expected.
- Decimal strings must remain exact, including leading zero runs, trailing digits, absence or presence of the decimal point, and line-level string literal concatenation.
- Since the table uses maximum significand values, many strings are intentionally very long and exercise conversion-table bounds and carry/rounding behavior in fixed formatting.

## Dependencies

- Depends on earlier declarations in this file: `using namespace std`, `double_to_chars_testcase`, and the opening of `double_fixed_precision_to_chars_test_cases_4[]`.
- Depends on `<charconv>` for `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- Depends on `<optional>` through the testcase type's `optional<int> precision`.
- Depends on `<cstring>` for the later `strlen`, `memset`, and `memcmp` checks.
- Depends on `<testsuite_hooks.h>` for `VERIFY`.
- Requires the file-level DejaGnu constraints: C++17, IEEE floating point, and a size32plus target.

## Risks

- Boundary risk: the chunk starts and ends inside testcases. Editing or regenerating only this chunk can easily break string-literal concatenation or leave a partial testcase inconsistent with neighboring chunks.
- Data corruption risk is high because most expected strings are long exact decimal constants; a single digit change changes test semantics while remaining syntactically valid C++.
- Precision/string mismatch risk: each decimal expected value is tied to both the hex floating literal and the explicit fixed precision.
- Build/readability risk: the table is huge and generated-looking; manual edits are hard to review without independent regeneration or a high-precision oracle.
- Runtime coverage risk: failures from this chunk will surface only as generic `VERIFY` failures in the common harness unless the harness is augmented elsewhere to report the specific testcase.

## Unresolved Cross-Chunk References

- The `0x1.fffffffffffffp-358` testcase begins before this chunk at lines 47379-47381; this chunk contains only the tail of its expected string and closing initializer.
- The `0x1.fffffffffffffp+766` testcase continues after this chunk at line 50810; this chunk does not contain its full expected string or closing initializer.
- The array declaration, table-opening comment, and earlier exponent coverage are outside this chunk.
- The remaining entries after `p+766`, the closing brace for `double_fixed_precision_to_chars_test_cases_4[]`, and subsequent precision tables are outside this chunk.
- The test runner `test01()` and `main()` are outside this chunk, so execution details are inferred from later file structure rather than implemented here.


### chunk_72a02eea318c_0017 lines 50810-54404

# Chunk Research: chunk_72a02eea318c_0017

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 50810-54404

## Scope

This chunk is a data-only slice of the libstdc++ C++17 `std::to_chars` double tests. It begins inside the final string literal fragment for the `{0x1.fffffffffffffp+766, chars_format::fixed, 0, ...}` testcase, then contains the remainder of `double_fixed_precision_to_chars_test_cases_4[]` through its closing brace at line 51839. It then enters `double_general_precision_to_chars_test_cases[]` at line 51841 and continues through the complete `{0x1.0e294eebc7d2cp+754, chars_format::general, 227, ...}` testcase.

The fixed-format portion continues the table that tests maximum mantissas. Complete visible fixed records run from `0x1.fffffffffffffp+767` through `0x1.fffffffffffffp+1023`, all with `chars_format::fixed` and precision `0`. The general-format portion starts with special values and broad precision/notation tests, then reaches generated transition cases for general formatting with precisions up to `227`.

## APIs And Data Shape

The visible records use the `double_to_chars_testcase` type declared earlier in the file:

- `double value`
- `chars_format fmt`
- `optional<int> precision`
- `const char* correct`

All complete visible records use the constructor form with an explicit precision:

```c++
{value, chars_format::fixed_or_general, precision, "expected"}
```

The tested library API is the precision-taking overload of `std::to_chars` for `double`:

```c++
to_chars(buffer, buffer + correct_len, value, fmt, *precision)
```

The chunk contributes 257 visible fixed-format initializer starts and 1,650 general-format initializer starts, including the four special `double_inf`/`double_nan` general cases. Expected outputs are adjacent C string literals, so each multi-line decimal oracle is one compile-time `const char*`.

## Control Flow

There is no executable control flow in this line range; it is constexpr testcase data. Runtime flow is supplied later by `test01()`:

1. `main()` calls `test01()`.
2. `test01()` calls `handle_testcases(double_fixed_precision_to_chars_test_cases_4)` and later `handle_testcases(double_general_precision_to_chars_test_cases)`.
3. The lambda iterates each testcase with structured binding.
4. Because these records have engaged `precision`, it calls the precision-taking `std::to_chars` overload.
5. It verifies `errc{}`, exact returned pointer advancement, and byte-for-byte equality with `correct`.
6. It repeats the conversion with a buffer one byte too small and verifies `errc::value_too_large` with the pointer at the short-buffer end.

For this chunk, the effective tested behavior is exact fixed-format integer output for enormous finite doubles, exact general-format notation selection and rounding, plus the too-small-buffer error path for both groups.

## State And Invariants

The arrays are `inline constexpr`, so this chunk only contributes immutable program state. There are no local variables, mutations, functions, or branches in the chunk itself.

Important visible invariants:

- The fixed-format tail uses `chars_format::fixed`, precision `0`, positive hexadecimal floating literals with maximum mantissa, and expected outputs without decimal points.
- The fixed values proceed monotonically by binary exponent from the previous chunk's `+766` boundary through maximum finite `0x1.fffffffffffffp+1023`.
- `double_fixed_precision_to_chars_test_cases_4[]` closes at line 51839; the next array is `double_general_precision_to_chars_test_cases[]`.
- The general-format table begins with zero, negative zero, infinities, NaNs, and ordinary signed values at precision `4`.
- General corner cases include min subnormal, max subnormal, min normal, max normal, maximum-length finite output, negative and zero precision semantics, trailing-zero trimming, fixed/scientific notation transitions, and rounding that can change the scientific exponent `X`.
- Later general records in this chunk are dense transition pairs around powers of ten and notation boundaries. Adjacent hexadecimal literals often differ by one least-significant bit and expect different fixed/scientific outputs.

## Dependencies

Direct dependencies are declared earlier in the file:

- `<charconv>` provides `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<optional>` provides the testcase `precision` field.
- `<cstring>` is used by the later harness for `strlen`, `memset`, and `memcmp`.
- `<limits>` provides `double_inf` and `double_nan`.
- `<testsuite_hooks.h>` provides `VERIFY`.

The file-level DejaGnu directives require C++17, IEEE floating-point support, and a size32plus target. The expected values come from the imported MSVC STL/Ryu-oriented testcase corpus noted in the file header and local comments.

## Risks And Edge Cases

- The start boundary is inside the `0x1.fffffffffffffp+766` fixed expected string. That testcase cannot be fully validated from this chunk alone.
- The chunk has an internal array boundary. Any report or tooling that assumes one chunk maps to one initializer will miss that lines 50810-51839 are fixed tests and 51841-54404 are general tests.
- The decimal oracle strings are extremely long. A single digit edit, missing literal fragment, or reordered fragment changes the exact `memcmp` expectation.
- Adjacent string-literal concatenation is intentional. Adding punctuation between fragments would break the expected output or the C++ syntax.
- Fixed precision `0` for very large values stresses integer decimal generation, buffer sizing, and maximum finite binary64 formatting.
- General precision tests are sensitive to C/C++ general-format rules: precision interpretation, trailing-zero trimming, decimal point removal, round-to-even behavior, and selection between fixed and scientific notation after trial scientific rounding.
- Several general cases rely on neighboring hexadecimal literals around transition thresholds; preserving the exact hex literal spelling is as important as preserving the decimal string.
- The verification buffer is exactly `correct_len` bytes and intentionally lacks a null terminator. This matches `to_chars`, but it makes expected lengths part of the oracle.

## Unresolved Cross-Chunk References

- The declaration and early records of `double_fixed_precision_to_chars_test_cases_4[]` are before this chunk, including the comment that explains the maximum-mantissa coverage.
- The full `0x1.fffffffffffffp+766` fixed testcase begins before line 50810.
- `double_general_precision_to_chars_test_cases[]` continues after line 54404 with further transition records and later high-precision cases.
- The `double_to_chars_testcase` struct, helper constants, includes, and DejaGnu directives are defined near the top of the file.
- The consuming `test01()` lambda and `main()` are near the end of the file, outside this chunk.
- Other testcase arrays in the same file cover no-precision, scientific precision, fixed precision, and hex precision behavior and are needed for a complete per-file interpretation.


### chunk_2cbe336b8d98_0018 lines 54405-57028

# Chunk Research: chunk_2cbe336b8d98_0018

Source path: `sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/double.cc`
Line range: 54405-57028

## Scope and Role

This chunk is the tail of the libstdc++ `std::to_chars` double-formatting run test. It begins inside the already-open `double_general_precision_to_chars_test_cases` array, completes that array, defines the complete `double_hex_precision_to_chars_test_cases` array, and contains the only execution harness in the file: `test01()` plus `main()`.

The visible data primarily verifies precision overload behavior for `chars_format::general` and `chars_format::hex`. The general-format portion concentrates on very large finite doubles near decimal powers and near `numeric_limits<double>::max()`, using long expected strings to exercise fixed-versus-scientific notation selection, exponent transitions, and rounding. The hex-format portion covers special values, boundary IEEE values, exponent formatting, precision handling, carry propagation, round-to-even behavior, and leading-hexit rounding.

## Visible APIs and Entry Points

- `double_general_precision_to_chars_test_cases` is completed in this range at line 56872. The array declaration starts before this chunk, so the chunk-local lines are only the final segment of the initializer.
- `double_hex_precision_to_chars_test_cases` is fully defined at lines 56874-56978 as an `inline constexpr double_to_chars_testcase[]`.
- `test01()` at lines 56980-57022 is the test driver for every testcase array in the file, including arrays defined in earlier chunks and the arrays finished or defined here.
- `main()` at lines 57024-57028 calls `test01()` and returns implicitly.
- The harness directly uses the C++17 `<charconv>` APIs `std::to_chars(char*, char*, double, chars_format)` and `std::to_chars(char*, char*, double, chars_format, int)`.
- The harness validates `std::to_chars_result::ec`, `std::to_chars_result::ptr`, successful `errc{}`, and failure `errc::value_too_large`.
- The harness uses `VERIFY` from `<testsuite_hooks.h>` for assertions and uses `strlen`, `memset`, and `memcmp` from `<cstring>`.

## Test Data Covered

- Lines 54405-56872 contain 809 visible `chars_format::general` testcase initializers, continuing a table that began before this chunk.
- The initial visible general cases are paired adjacent hexadecimal literals around powers of ten, such as `0x1.51b3a2a6b9c76p+757` and `0x1.51b3a2a6b9c77p+757`, with precision values from 228 upward. These pairs test whether rounding and notation selection cross from long fixed decimal output to normalized scientific output.
- The later general cases reach precision 309 and exponents near `+1023`, including `0x1.fffffffffffffp+1023`, the maximum finite double.
- Lines 56850-56871 add a targeted UCRT-related rounding regression value, `0x1.88e2d605edc3dp+345`, checked at precision 105 and then descending precisions 19 through 1.
- Lines 56874-56978 contain 84 visible `chars_format::hex` testcase initializers.
- Hex special-value cases cover positive and negative zero, infinity, NaN, and a normal signed value with precision 4.
- Hex corner cases cover min subnormal, max subnormal, min normal, max normal, and a representative ordinary value with 13 hex digits after the point.
- Hex exponent cases verify exponent text for negative, zero, and positive binary exponents, including multi-digit exponents such as `p-1009` and `p+1009`.
- Hex precision cases assert that negative precision requests full precision, zero precision omits the fractional point, and higher precision appends or preserves fractional hex digits.
- Hex rounding cases test every fractional hexit position, all combinations of least-significant bit, round bit, and trailing bits, carry propagation within the fraction, carry into the leading hexit, and rounding decisions when precision is zero.

## Control Flow

- `main()` calls `test01()`.
- `test01()` defines a generic lambda `handle_testcases` that accepts any testcase array by const reference.
- For each structured binding `[value, fmt, precision, correct]`, the lambda computes `correct_len = strlen(correct)`.
- It allocates an automatic `char buffer[correct_len]` and fills it with NUL bytes.
- It calls the precision overload of `to_chars` when `precision` contains a value, otherwise the non-precision overload.
- The success path verifies that `result.ec == errc{}`, that the returned pointer advanced exactly `correct_len` bytes, and that the buffer content exactly matches the expected byte string.
- The lambda then reuses the same buffer with an end pointer one byte too small, `buffer + correct_len - 1`.
- The too-small-buffer path verifies `errc::value_too_large` and confirms `result.ptr == buffer + correct_len - 1`.
- `test01()` invokes the lambda over all testcase arrays in a fixed order: baseline shortest tests, scientific precision arrays 1-4, fixed precision arrays 1-4, the general precision array completed in this chunk, and the hex precision array defined in this chunk.

## State and Data Dependencies

- The testcase record type `double_to_chars_testcase` is defined earlier in the file. It stores `double value`, `chars_format fmt`, `optional<int> precision`, and `const char* correct`.
- `double_inf` and `double_nan` are earlier `inline constexpr` constants used by the hex table in this chunk.
- The visible arrays are `inline constexpr`, so the source primarily contributes static test data rather than mutable runtime state.
- The only mutable runtime state in this chunk is local to `test01()`: `correct_len`, the automatic output buffer, and the two `to_chars_result` values per testcase.
- The output buffer intentionally has no extra terminator space and is compared with `memcmp`, matching `to_chars` semantics: `to_chars` writes characters but does not NUL-terminate.
- `precision` is an `optional<int>`; because every testcase in this chunk provides an explicit precision, all visible chunk-local table entries exercise the precision overload. The lambda still supports non-precision cases from earlier arrays.

## Dependencies

- Language/runtime requirements come from the file-level DejaGnu directives outside this chunk: C++17, IEEE floating-point, and `size32plus`.
- `<charconv>` supplies `std::to_chars`, `std::to_chars_result`, `std::chars_format`, and `std::errc`.
- `<optional>` supplies `std::optional<int>` in the testcase structure defined earlier.
- `<cstring>` supplies `strlen`, `memset`, and `memcmp`.
- `<limits>` supplies the earlier infinity and NaN constants used by the visible hex table.
- `<testsuite_hooks.h>` supplies `VERIFY`.
- Correctness depends on the implementation under test following the C++ `to_chars` formatting rules for double, including general-format precision selection, hexfloat precision semantics, IEEE special-value spelling, rounding, and buffer-exhaustion behavior.

## Risks and Invariants

- The chunk starts mid-array. Any isolated edit or extraction must preserve the opening declaration from the previous chunk and the closing brace at line 56872.
- Expected decimal strings are extremely long and adjacent cases often differ by only a few digits. Manual edits have high risk of introducing silent expectation corruption.
- The `char buffer[correct_len]` automatic array is a GCC extension if interpreted strictly as C++, because `correct_len` is not a constant expression. This is acceptable in the GCC testsuite context but is a portability constraint.
- The too-small-buffer test uses `buffer + correct_len - 1`. The visible expected strings are non-empty, so the pointer remains within the allocated buffer. Empty expected strings would make this harness invalid.
- The harness assumes `to_chars` leaves the returned pointer at the end pointer on `value_too_large`. A conforming or implementation-specific change in failure pointer behavior would break many tests at once.
- Since `to_chars` does not NUL-terminate, the `memset` is only defensive initialization; the actual validation relies on exact byte count and `memcmp`.
- Negative precision has special intended behavior in this imported test data: for general format earlier comments say it maps to `P == 6`, while in the visible hex table it requests full precision. Implementations must preserve those format-specific semantics expected by these tests.
- Hex zero-precision cases exercise subtle rounding of subnormal leading hexits and normal leading hexits. These are compact but high-value cases because they can expose mistakes in treating the implicit leading bit and tie-breaking.

## Unresolved Cross-Chunk References

- The declaration and earlier content of `double_general_precision_to_chars_test_cases` are outside this chunk, starting at line 51841. This chunk only completes that array.
- Earlier chunks define `double_to_chars_testcase`, `double_inf`, `double_nan`, and all includes and `using namespace std;`.
- `test01()` invokes `double_to_chars_test_cases`, `double_scientific_precision_to_chars_test_cases_1` through `_4`, and `double_fixed_precision_to_chars_test_cases_1` through `_4`, all defined before this chunk.
- The generated or imported origin of the long expected decimal strings is not visible here; this chunk records expectations but does not include the generator or derivation method.
- The actual `std::to_chars` implementation being tested is outside the testsuite file, in libstdc++ library sources.

