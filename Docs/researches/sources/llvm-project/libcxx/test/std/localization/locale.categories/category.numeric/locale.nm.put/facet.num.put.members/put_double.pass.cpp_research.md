# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_double.pass.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6388da77121d_0001: lines 1-6302
- chunk_6cd760d040b1_0002: lines 6303-12591
- chunk_6cd71b3a520a_0003: lines 12592-14293

## Synthesized Findings

### chunk_6388da77121d_0001 lines 1-6302

# Chunk Research: chunk_6388da77121d_0001

Source: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_double.pass.cpp`
Line range: 1-6302

## Scope

This chunk is the opening 6302 lines of a libc++ conformance test for `std::num_put<char, OutputIterator>::put(..., double)`. It contains the file prologue, includes, local test facet definitions, all of `test1()`, all of `test2()`, and the beginning of `test3()`. The exercised behavior is double formatting through `num_put` under many combinations of stream precision, `fmtflags`, locale punctuation, width, fill, and alignment.

## APIs And Entry Points

- Tested standard API: `std::num_put<char, cpp17_output_iterator<char*> >::put(iter_type, std::ios_base&, char_type fill, double) const`.
- Local typedef: `F` aliases `std::num_put<char, cpp17_output_iterator<char*> >`.
- Local facet `my_facet` derives from `F` and exposes only an explicit `refs` constructor. It is used to call `put` directly without relying on stream insertion.
- Local punctuation facet `my_numpunct` derives from `std::numpunct<char>` and overrides:
  - `do_decimal_point()` to return `';'`.
  - `do_thousands_sep()` to return `'_'`.
  - `do_grouping()` to return `"\1\2\3"`, producing right-to-left groups of 1, then 2, then repeated 3 digits.
- Test entry points visible in this chunk:
  - `test1()` begins at line 42 and fully tests default floating formatting for `+0.0`.
  - `test2()` begins at line 3001 and fully tests default floating formatting for `1234567890.125`.
  - `test3()` begins at line 5960 and is only partially included; this chunk covers its setup and early fixed-format zero cases through line 6302.
- The file-level `main()` and calls to `test1()` through `test6()` are outside this chunk, starting near the end of the full file.

## Control Flow

1. Lines 1-23 declare the libc++ test target, include standard headers used by the test, and include libc++ test support headers `test_macros.h` and `test_iterators.h`.
2. Lines 25-40 define the local facet types used by every test function in this file.
3. `test1()` allocates a `char str[200]`, constructs the classic locale `lc`, constructs `lg` by installing `my_numpunct` into `lc`, and creates `const my_facet f(1)`. It then formats `double v = +0.` using default floating notation, corresponding to `%g` behavior.
4. `test1()` iterates through precision values `0`, `1`, `6`, `16`, and `60`. For each precision it tests both `nouppercase` and `uppercase`, both `noshowpos` and `showpos`, both `noshowpoint` and `showpoint`, both locales `lc` and `lg`, and widths `0` and `25` with `left`, `right`, and `internal` alignment where width is nonzero.
5. Every leaf case in `test1()` calls `f.put(cpp17_output_iterator<char*>(str), ios, '*', v)`, builds `std::string ex(str, base(iter))`, asserts the exact formatted output, and asserts that `ios.width()` has been reset to `0`.
6. `test2()` repeats the same default floating `%g` test matrix for `double v = 1234567890.125`. It verifies exponential notation at lower precision, uppercase exponent spelling under `uppercase`, fixed-looking decimal output at higher precision, locale decimal replacement, and locale digit grouping when the formatted integer part is eligible for grouping.
7. `test3()` resets the same local state, sets `std::fixed(ios)`, and begins `%f`-style fixed formatting tests for `double v = +0.`. Within the visible range it covers `precision(0)`, `nouppercase`, both sign and showpoint modes, both locales, and the first `uppercase`/`noshowpos`/`noshowpoint` classic-locale block. The chunk ends immediately after an assertion at line 6302, before that block finishes.

## State And Data Flow

- Each test function owns its buffer, locale objects, facet object, `double` value, and `std::ios ios(0)` state. No global mutable state is introduced in this chunk.
- Formatting state is carried in `ios`: `precision`, `floatfield`, `uppercase`, `showpos`, `showpoint`, `width`, and adjustment flags are repeatedly mutated before each `put` call.
- The output iterator writes into the raw `char str[200]` buffer. The returned iterator is converted with `base(iter)` from `test_iterators.h`, and the half-open range `[str, base(iter))` is copied into `std::string ex` for comparison.
- The fill character is always `'*'`. Width padding expectations verify `left`, `right`, and `internal` placement. For positive values with `showpos`, `internal` keeps the leading `+` before the fill characters.
- `ios.width()` is intentionally set before many calls and then asserted back to `0` after every `num_put::put`, confirming the standard width-reset side effect.
- The classic locale preserves `'.'` as the decimal point and has no visible thousands separator in these expected strings. The custom locale changes decimal points to `';'` and, when grouping applies to a nontrivial integer part, inserts separators such as `1_234_567_89_0`.
- `std::uppercase` affects exponent letters in default floating exponential cases, changing `e` to `E`. It has no visible effect for zero cases without exponents and no visible effect on the fixed-format zero cases shown here.

## Dependencies

- C++ standard library headers: `<locale>`, `<ios>`, `<cassert>`, `<streambuf>`, and `<cmath>`. In this visible chunk, `<cmath>` is included but not yet used; later chunks likely use it for special floating values.
- libc++ test support:
  - `test_iterators.h` provides `cpp17_output_iterator` and `base(iter)`.
  - `test_macros.h` supplies common libc++ test macros, though no macro from it is visibly used in this range.
- The test is marked `XFAIL: win32-broken-printf-g-precision`, indicating known platform sensitivity around `%g` precision behavior on affected Windows configurations.
- Runtime behavior depends on the implementation's `num_put` formatting pipeline, its C/POSIX formatting backend, locale punctuation application, and iostream width/alignment semantics.

## Risks And Edge Cases

- The file is a generated or mechanically expanded test matrix. Manual edits to individual expected strings are error-prone because many cases differ only by one flag, locale, or fill placement.
- The exact `%g` behavior at precision `0`, especially exponent selection and significant digit handling, is platform-sensitive enough to require the existing Windows XFAIL.
- Very high precision (`60`) produces long output strings. The local buffer is `char str[200]`, which is sufficient for the visible expected outputs but depends on the matrix staying within that bound.
- Locale grouping for `1234567890.125` is intentionally unusual because `"\1\2\3"` creates outputs such as `1_234_567_89_0`; this is easy to misread as an incorrect grouping pattern if the custom facet definition is not considered.
- Many width `25` assertions become no-padding cases once the formatted numeric text exceeds the width, especially at precision `60`. Those assertions still matter because they verify width reset even when padding is not emitted.
- The chunk boundary cuts through a nested block in `test3()`, so local control-flow balance and complete fixed-format coverage cannot be determined from this chunk alone.
- `std::ios ios(0)` is reused through deeply nested flag changes. The code relies on manipulators replacing only the intended flags while preserving prior precision and other state.

## Unresolved Cross-Chunk References

- `test3()` continues after line 6302. The custom-locale uppercase `noshowpos`/`noshowpoint` block and the rest of the fixed-format zero matrix are outside this chunk.
- Later chunks define and/or complete `test4()`, `test5()`, and `test6()`, which likely cover additional values or floatfield modes such as scientific/hex formatting and special values.
- `main()` is outside this chunk, so this chunk alone does not show how the test functions are sequenced or what final process return value is expected.
- The uses of `<cmath>` are not resolved in this range; any `isinf`, `isnan`, or special floating-point value checks must be inspected in later chunks.
- Any complete assessment of this source file's total assertion count, full line balance, and final coverage matrix requires merging this chunk with the remaining chunk reports.


### chunk_6cd760d040b1_0002 lines 6303-12591

# Chunk Research: chunk_6cd760d040b1_0002

Source path: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_double.pass.cpp`  
Line range: 6303-12591

## Scope

This chunk is a large, repetitive libc++ conformance-test slice for `std::num_put<char, cpp17_output_iterator<char*>>::put(..., double)`. It exercises formatting of `double` values through a custom `my_facet`, a `std::ios` formatting state, classic locale punctuation, and a custom `my_numpunct` locale that changes decimal point to `';'`, thousands separator to `'_'`, and grouping to `"\1\2\3"`.

The range begins inside `test3()` at the end of one already-started assertion block for fixed-format positive zero. It then covers the rest of `test3()`, all of `test4()` and `test5()`, and the opening of `test6()` through a partially visible assertion setup. It does not include the file-level fixture definitions, the start of `test3()`, the rest of `test6()`, or `main()`.

## APIs And Test Surface

- The tested API is `my_facet::put(cpp17_output_iterator<char*>(str), ios, '*', v)`, inherited from `std::num_put<char, cpp17_output_iterator<char*>>`.
- Each call writes into `char str[200]`, returns an output iterator, and converts the produced range into `std::string ex(str, base(iter))`.
- Every complete visible call checks two invariants: the exact formatted string and `ios.width() == 0` after insertion.
- Formatting dimensions covered in this chunk are:
  - numeric value: `+0.0`, `1234567890.125`, `-0.0`, and the start of another `1234567890.125` test;
  - floatfield: fixed `%f` in `test3()`/`test4()`, scientific `%e` in `test5()` and the start of `test6()`;
  - precision: full visible coverage for `test3()` precision 1, 6, 16, and 60 plus the tail of precision 0; `test4()` and `test5()` precision 0, 1, and 6 with empty precision 16 and 60 blocks; `test6()` begins precision 0 only;
  - flags: `nouppercase`/`uppercase`, `noshowpos`/`showpos`, `noshowpoint`/`showpoint`;
  - locale: classic `lc` and custom `lg`;
  - width and adjustment: width 0 and width 25 under `left`, `right`, and `internal`, with `'*'` fill.

## Control Flow

The control flow is straight-line nested test enumeration. For each value and format mode, the code mutates one `std::ios ios(0)` object through manipulators, then repeatedly calls `f.put()` under a Cartesian product of flags, locales, widths, and alignment modes.

`test3()` continues fixed-format positive-zero checks. The chunk starts at the final `ios.width() == 0` check of a block that began before line 6303, then continues custom-locale, showpoint, showpos, uppercase, and higher-precision cases. With fixed `+0.0`, precision 0 produces `0` or `0.` when `showpoint` is set; precision 1 and above produce decimal zeros such as `0.0`, `0.000000`, and long zero tails. Under the custom locale the decimal point becomes `;`.

`test4()` constructs `v = 1234567890.125`, sets `std::fixed(ios)`, and validates fixed decimal output. Precision 0 rounds/truncates to `1234567890` with optional decimal point under `showpoint`; precision 1 yields `1234567890.1`; precision 6 yields `1234567890.125000`. In the custom locale, integer grouping is applied as strings such as `1_234_567_89_0` and the decimal separator becomes `;`. `showpos` adds `+`, and `internal` padding places fill characters after the sign, e.g. `+***1_234_567_89_0;125000`.

`test5()` constructs `v = -0.0`, sets `std::scientific(ios)`, and validates scientific notation. Precision 0 produces forms such as `-0e+00` and `-0.e+00`; precision 1 produces `-0.0e+00`; precision 6 produces `-0.000000e+00`. `uppercase` switches the exponent marker to `E`. The custom locale changes only the decimal point in the mantissa, e.g. `-0;000000e+00`; no thousands grouping is relevant for the zero mantissa. `internal` padding preserves the sign at the front and inserts fill between sign and magnitude.

`test6()` starts another scientific-notation block for `v = 1234567890.125`. The visible part covers setup and the first precision-0, `nouppercase`, `noshowpos`, `noshowpoint` checks for classic and custom locales, expecting `1e+09` with width and alignment variants. The chunk ends immediately after constructing `ex` for the first `showpoint`/classic-locale case, before the corresponding assertions.

## State And Invariants

- `str` is reused for every output operation. Correctness depends on building `ex` from the returned iterator rather than relying on null termination or clearing the buffer.
- `ios` is intentionally reused inside each test function. Formatting flags persist until changed by manipulators, so the nested structure is part of the test contract.
- `ios.width()` is reset to zero after every complete `num_put::put` call, matching formatted-output width semantics.
- The fill character is always `'*'`; width 25 cases validate exact padding length and placement.
- `std::left` pads after the entire formatted field, `std::right` pads before it, and `std::internal` pads between sign and magnitude only when a sign is present. Without a sign, internal behaves like right alignment in the visible cases.
- Locale-sensitive decimal point replacement is validated for both fixed and scientific formats. Locale-sensitive grouping is visible for the nonzero fixed integer part in `test4()`.
- `showpoint` forces a decimal point for precision-0 fixed/scientific outputs and preserves decimal notation for zero cases.
- `showpos` affects positive values, including `+0.0` and `1234567890.125`; negative zero retains its `-` sign regardless of `showpos`.
- `uppercase` affects the scientific exponent marker (`e` vs `E`) but does not affect fixed-format digit strings.

## Dependencies

- File-level dependencies outside this chunk define `my_facet`, `my_numpunct`, typedef `F`, included headers, `cpp17_output_iterator`, and `base(iter)`.
- The tests depend on C++ standard iostream and locale behavior: `std::num_put`, `std::ios`, `std::locale`, `std::numpunct`, `std::fixed`, `std::scientific`, `std::showpos`, `std::showpoint`, `std::uppercase`, and alignment manipulators.
- The exact floating-point strings depend on the library's `num_put` implementation and its underlying floating formatting path. The file has an `XFAIL: win32-broken-printf-g-precision` marker near the top, but this chunk's fixed/scientific checks still rely on platform-consistent formatting of these selected values.
- Test assertions rely on `<cassert>` and run only when assertions are enabled in the libc++ test harness.

## Risks

- The chunk is boundary-fragile: line 6303 starts after the corresponding `f.put()` and `assert(ex == ...)`, while line 12591 ends before an assertion. A merged report must avoid treating those partial fragments as complete standalone tests.
- The nested structure is highly repetitive; manual edits can easily update one locale, width, sign, or uppercase branch while missing its parallel branch.
- Expected strings encode several rules at once: numeric rounding, sign handling, locale punctuation, grouping, field width, fill count, and alignment. A one-character change may represent a real standard-library regression rather than cosmetic output.
- `std::ios` flag state is persistent. Moving or deleting a manipulator can silently affect many following assertions.
- Grouping strings such as `1_234_567_89_0` look unusual but are intentional consequences of `my_numpunct::do_grouping() == "\1\2\3"`.
- The `char str[200]` buffer is large enough for visible expectations, including precision-60 zero strings. Any future precision expansion would need to re-check buffer capacity.
- Empty precision-16 and precision-60 blocks in `test4()` and `test5()` appear deliberate placeholders or generated omissions. Filling them in requires matching the generator/test pattern across adjacent chunks, not guessing locally.

## Unresolved Cross-Chunk References

- Lines before 6303 are needed to reconstruct the complete beginning of `test3()`, including its setup, `std::fixed(ios)`, value assignment, and the assertion block that line 6303 closes.
- File header lines before this chunk define `my_facet`, `my_numpunct`, `F`, includes, and the custom locale behavior used throughout this range.
- Lines after 12591 are needed to finish the visible `test6()` `showpoint` assertion and the rest of the scientific positive-value matrix.
- `main()` is outside this chunk, so this range alone does not show which test functions are invoked or in what order.
- Adjacent chunks are needed to compare the `%g`, `%f`, and `%e` matrices for positive zero, positive nonzero, negative zero, and positive scientific cases across the whole file.


### chunk_6cd71b3a520a_0003 lines 12592-14293

# Chunk Research: chunk_6cd71b3a520a_0003

Source path: `sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_double.pass.cpp`
Line range: 12592-14293

## Scope And Purpose

This chunk is the final slice of a libc++ conformance test for `std::num_put<char, cpp17_output_iterator<char*> >::put(iter_type, ios_base&, char_type, double)`. It covers the tail of `test6()`, where the value under test is the positive double `1234567890.125` formatted with `std::scientific(ios)`, and then the file-level `main()` that invokes all six test functions.

The line range starts in the middle of the `test6()` assertion matrix: line 12592 is already inside the `ios.precision(0)`, `std::nouppercase`, `std::noshowpos`, `std::showpoint`, classic-locale case. The setup for `test6()` and the first no-showpoint precision-0 assertions are immediately before this chunk.

## APIs And Test Surface

- The exercised API is `f.put(cpp17_output_iterator<char*>(str), ios, '*', v)`, where `f` is a `my_facet` derived from `std::num_put<char, cpp17_output_iterator<char*> >`.
- Each call writes formatted output into the local `char str[200]` buffer through `cpp17_output_iterator<char*>`.
- `base(iter)` from `test_iterators.h` is used to recover the raw `char*` after the output iterator returns, and `std::string ex(str, base(iter))` captures exactly the characters written.
- Each scenario asserts both the generated string and the postcondition `ios.width() == 0`.
- The visible `main(int, char**)` calls `test1()` through `test6()` and returns `0`; the visible chunk therefore closes the complete test file but does not define most of the helper types or earlier test functions.

The chunk checks scientific `%e`-style output for positive `1234567890.125` under these visible formatting dimensions:

- `precision(0)`: continued from the previous chunk, with expected forms such as `1.e+09`, `1;e+09`, `+1e+09`, `1E+09`, and `+1;E+09` depending on `showpoint`, locale, sign, and uppercase state.
- `precision(1)`: a full matrix around `1.2e+09` / `1;2e+09` and uppercase `1.2E+09` / `1;2E+09`.
- `precision(6)` and `precision(16)`: present only as empty blocks in this range, so they intentionally contribute no assertions here.
- `precision(60)`: a full matrix around `1.234567890125000000000000000000000000000000000000000000000000e+09` and uppercase `E+09`, with the custom locale replacing the decimal point with `;`.

## Control Flow

The control flow is a deeply nested, generated-style assertion matrix rather than algorithmic branching:

1. `test6()` has already selected `std::scientific(ios)` before this chunk.
2. The visible code mutates `ios` flags through `std::nouppercase`, `std::uppercase`, `std::noshowpos`, `std::showpos`, `std::noshowpoint`, `std::showpoint`, `std::left`, `std::right`, and `std::internal`.
3. It alternates between `ios.imbue(lc)` for `std::locale::classic()` and `ios.imbue(lg)` for the custom `my_numpunct` locale.
4. For each active locale/alignment/sign/showpoint/uppercase combination, it sets either `ios.width(0)` or `ios.width(25)`, calls `f.put(...)`, builds `ex`, and asserts the exact result.
5. The last visible control transfer is `main()`, which linearly invokes `test1()`, `test2()`, `test3()`, `test4()`, `test5()`, and `test6()`.

There are no loops, exceptions, allocations, or conditional branches in this chunk. The nested block structure exists to reset and scope stream state changes in a predictable order.

## State And Data

- Mutable state is held in the local `std::ios ios(0)` object initialized before the chunk. This chunk changes its precision, uppercase flag, showpos flag, showpoint flag, adjustment field, locale, and width.
- The tested numeric value `v` is `1234567890.125`, defined before this line range.
- `str` is reused as the output buffer for every assertion. The code does not clear it between calls because each expected string is constructed from `[str, base(iter))`, not from null termination.
- `ios.width(25)` is one-shot state. Every `f.put(...)` call must consume it and reset it to zero; every case asserts this postcondition.
- The fill character is always `'*'`, so width padding checks depend on exact output length.
- With `showpos`, `std::internal` padding is expected after the leading `+` and before the rest of the significand, for example `+*****************1.2e+09` in precision-1 cases. Without a sign, `internal` behaves like right padding for these positive scientific strings.
- The custom locale affects only the decimal point in these scientific outputs: `.` becomes `;`. The configured thousands separator and grouping from `my_numpunct` are not visibly used for scientific notation in this chunk.
- For `precision(60)`, all width-25 alignments produce no padding because the formatted representation is already longer than the requested width.

## Dependencies And Integration Points

- Standard-library dependencies visible from the file setup are `<locale>`, `<ios>`, `<cassert>`, `<streambuf>`, and `<cmath>`.
- Test-suite dependencies are `test_macros.h` and `test_iterators.h`; this chunk specifically depends on `cpp17_output_iterator` and `base(iter)`.
- `my_facet`, `my_numpunct`, `F`, `lc`, `lg`, `f`, `str`, `v`, and `ios` are declared before the chunk.
- The expected strings depend on the C/C++ floating formatting rules used by `num_put` for `scientific`, precision, uppercase, sign, showpoint, locale decimal point substitution, field width, fill, and adjustment.
- The file has an earlier `XFAIL: win32-broken-printf-g-precision` annotation. This chunk itself uses scientific formatting, but the whole test is still governed by the file-level lit metadata.

## Risks And Invariants

- The chunk starts mid-case, so reading it alone can make the first assertions appear to lack setup for precision, flags, locales, `str`, `ios`, and `v`.
- The assertion matrix is repetitive and syntactically fragile. A single copied expected string, padding count, exponent letter, decimal character, or sign placement error would compile but fail only one narrow case.
- `ios.width()` reset is part of the behavioral contract under test. Removing those assertions would miss regressions where `num_put::put` formats correctly but leaves stream width state stale.
- The custom locale cases must use `;` only where a decimal point appears. Scientific exponent syntax remains `e+09` or `E+09`; grouping and thousands separators are not expected in the significand or exponent.
- `std::showpoint` has no visible effect for precision-1 and precision-60 scientific output because those formats already contain fractional digits; it is meaningful for precision-0 cases by forcing `1.e+09` / `1;E+09`.
- Empty `precision(6)` and `precision(16)` blocks are suspicious if viewed without generation context, but they are explicitly present in the source. A merged report should verify whether neighboring chunks or generator policy explain why no assertions are emitted for those precisions in `test6()`.
- The `char str[200]` buffer is large enough for the visible expected strings, including precision-60 output with padding not applied. If future precision cases grow beyond this, the raw output-iterator buffer would need review.

## Unresolved Cross-Chunk References

- Lines before 12592 define the file header, lit metadata, includes, `F`, `my_facet`, `my_numpunct`, and `test1()` through the start of `test6()`.
- The beginning of `test6()` at lines 12496-12591 sets up the buffer, locales, facet, value, `std::ios`, scientific mode, and the first precision-0 no-showpoint assertions.
- Previous chunks cover `test1()` through `test5()`, including `%g`, fixed `%f`, negative zero scientific cases, and earlier positive-value fixed/scientific matrices needed to understand coverage symmetry.
- The implementation of `std::num_put::put`, `cpp17_output_iterator`, and the libc++ locale/facet internals under test are outside this source file.
- The reason `precision(6)` and `precision(16)` are empty in `test6()` is not explained locally; this may be generator-driven or intentionally reduced coverage.

