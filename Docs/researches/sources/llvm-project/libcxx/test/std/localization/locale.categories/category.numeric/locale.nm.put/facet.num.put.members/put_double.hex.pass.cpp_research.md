# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_double.hex.pass.cpp

## Purpose

This libc++ conformance test verifies `std::num_put<char, OutputIterator>::put(iter_type, ios_base&, char_type, double)` when an `ios` object is configured with `std::hexfloat`. It focuses on exact textual formatting for `double` values in hexadecimal floating notation, including sign handling, locale decimal-point substitution, uppercase output, `showpoint`, `showpos`, field width, fill characters, alignment, and the postcondition that formatted insertion resets `ios.width()` to zero.

The test covers two representative values: negative zero (`-0.`) and a positive finite value (`1234567890.125`). Negative zero exercises sign preservation and zero mantissa formatting, while the finite value checks normalized hexadecimal significand/exponent output such as `0x1.26580b488p+30`.

## Important APIs and Data Structures

- `std::num_put<char, cpp17_output_iterator<char*> >`: the facet under test, aliased as `F`. Its `put` member writes into a C character buffer through the test iterator wrapper.
- `my_facet`: a thin public subclass of `F` that exposes a constructible facet instance with controlled reference count.
- `my_numpunct`: a custom `std::numpunct<char>` facet overriding `do_decimal_point()` to `';'`, `do_thousands_sep()` to `'_'`, and `do_grouping()` to `"\1\2\3"`. Only the decimal point is materially relevant for hexfloat assertions.
- `std::locale::classic()` and `std::locale(lc, new my_numpunct)`: provide the baseline locale and a locale with custom numeric punctuation.
- `std::ios ios(0)`: mutable formatting state used with manipulators including `std::hexfloat`, `std::uppercase`, `std::nouppercase`, `std::showpos`, `std::noshowpos`, `std::showpoint`, `std::noshowpoint`, `std::left`, `std::right`, and `std::internal`.
- `cpp17_output_iterator<char*>` and `base(iter)`: libc++ test helpers from `test_iterators.h` used to model the C++17 output iterator requirements and recover the raw end pointer after formatting.
- Platform macros `LC_SUFFIX`, `LG_SUFFIX`, `SP_LC_SUFFIX`, `SP_LG_SUFFIX`, `PADDING`, and `SP_PADDING`: normalize expected strings for `_AIX`, where printf-style hexfloat formatting of zero includes different decimal-point suffix behavior and therefore different padding lengths.

## Control Flow

`main` calls `test1()` and `test2()`.

`test1()` initializes a character buffer, the classic locale, the custom-punctuation locale, and `my_facet`, then formats `double v = -0.` with `std::hexfloat`. It exhaustively walks precision settings `0`, `1`, and `6`. For each precision, it repeats the same matrix:

- lowercase and uppercase formatting;
- no explicit positive sign and `showpos`;
- no forced decimal point and `showpoint`;
- classic and custom numeric-punctuation locales;
- width `0` and width `25`;
- `left`, `right`, and `internal` adjustment for padded cases.

Each leaf calls `f.put(cpp17_output_iterator<char*>(str), ios, '*', v)`, constructs a `std::string` from `str` to the returned iterator base, checks the exact expected output, and asserts that `ios.width() == 0`. For negative zero, `showpos` does not alter the output because the value already formats with `-`; uppercase changes `0x`/`p` to `0X`/`P`; `showpoint` determines whether zero includes a decimal-point marker, with AIX-specific expected suffixes.

`test2()` repeats the same broad formatting matrix for `double v = 1234567890.125`. It checks precision settings `0`, `1`, and `60`; precision `6` and `16` appear as empty blocks, documenting the intended precision matrix without active assertions there. Expected output is stable across active precisions because hexfloat output uses enough digits for the exact representation in this test. `showpos` adds a leading `+`; `internal` padding inserts fill after the sign for signed output, or after the `0x`/`0X` base prefix for unsigned positive output.

## Dependencies

The file depends on standard library headers `<locale>`, `<ios>`, `<cassert>`, `<streambuf>`, and `<cmath>`. The direct libc++ test-suite dependencies are `test_macros.h` and `test_iterators.h`; this test particularly relies on the C++17 output iterator shim and `base()` helper from the latter.

The test is also dependent on the platform C library's hexfloat formatting behavior through libc++'s `num_put` implementation path. The top-level `XFAIL: win32-broken-printf-a-precision` annotation records a known Windows failure mode around printf `%a` precision behavior. `_AIX` conditionals adjust expected zero-format suffix and padding lengths.

## Integration Points

This file lives under the libc++ standard localization tests for `locale.categories/category.numeric/locale.nm.put/facet.num.put.members`, so it integrates with the libc++ lit test runner as a standalone compile-and-run `.pass.cpp` test. It validates the observable contract of the `num_put` double overload under `std::hexfloat`, not an internal libc++ symbol directly.

Its assertions connect several library areas: `ios_base` format flags and width reset behavior, locale facet lookup for `numpunct`, output iterator compatibility, and the numeric conversion machinery used by `num_put`. Because the output strings include padding placement, the test also protects the interaction between formatted numeric conversion and field adjustment logic.

## Risks

The test is intentionally brittle about exact strings. That is appropriate for conformance, but it means any platform difference in C-library `%a`/`%A` formatting, decimal-point emission for zero, exponent spelling, or precision interpretation can cause failures unrelated to higher-level locale logic. The existing Windows XFAIL and AIX-specific suffix macros are evidence of this portability risk.

The nested hand-written matrix is large and repetitive, which makes maintenance error-prone. A mistaken expected padding length or copied assertion could hide a missing scenario or produce a misleading failure location. Empty precision blocks in `test2()` may also confuse readers because they imply coverage that is not actually asserted.

Custom `my_numpunct` defines grouping and thousands separator even though hexfloat formatting should not group digits here. If a future implementation accidentally applied grouping to hexfloat, the current expected strings would catch it, but the test does not explicitly explain that this is intentional.

## Test/Build Signals

This is a `.pass.cpp` libc++ test: success is signaled by clean compilation, execution of `main`, and no failed `assert`. It returns `0` after `test1()` and `test2()` complete.

Important failure signals include mismatched hexfloat spelling, incorrect locale decimal point substitution (`.` versus `;`), wrong uppercase conversion, incorrect `showpos` or negative-zero sign behavior, incorrect `showpoint` decimal marker handling, bad fill placement for `left`/`right`/`internal`, and failure to reset `ios.width()` to zero after each `num_put::put` call. The file is expected to be unsupported/failing under the annotated `win32-broken-printf-a-precision` configuration and uses `_AIX` expected-string variants for AIX builds.
