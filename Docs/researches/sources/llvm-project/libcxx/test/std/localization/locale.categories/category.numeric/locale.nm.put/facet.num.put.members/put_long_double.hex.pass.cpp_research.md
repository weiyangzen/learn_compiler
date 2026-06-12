# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_long_double.hex.pass.cpp

## Purpose

This libc++ conformance test validates `std::num_put<char, OutputIterator>::put(iter_type, ios_base&, char_type, long double) const` when the stream is in `std::hexfloat` mode. It checks exact hexadecimal floating-point spellings, signs, uppercase conversion, decimal-point localization, `showpoint`, field width, fill, alignment, precision insensitivity for hexfloat, and width reset behavior.

## Important APIs/Data Structures

- `F` aliases `std::num_put<char, cpp17_output_iterator<char*> >`; the test calls the long-double overload through the facet directly.
- `my_facet` derives from `F` and forwards the facet reference count.
- `my_numpunct` derives from `std::numpunct<char>` and overrides `do_decimal_point()` to return `;`, `do_thousands_sep()` to return `_`, and `do_grouping()` to return `"\1\2\3"`. In this test the important observable customization is the decimal point changing from `.` to `;`.
- Platform macros define expected suffixes and padding lengths. `_AIX` uses suffixes such as `.0` and `;0` for zero hexfloat forms, while other platforms use no suffix unless `showpoint` is active.
- `test1()` uses `long double v = -0.;` and `test2()` uses `long double v = 1234567890.125;`.
- Assertions build output strings from `char str[200]`, the returned `cpp17_output_iterator<char*>`, and `base(iter)`.

## Control Flow

`main` calls `test1()` and then `test2()`. `test1()` always runs. It creates classic and custom locales, applies `std::hexfloat`, and then walks a large nested matrix for negative zero. The matrix covers precision `0` and `1`, lowercase and uppercase, `showpos` and `noshowpos`, `showpoint` and `noshowpoint`, classic and custom locales, width `0` and width `25`, and left/right/internal adjustment with `'*'` fill. Every emission is compared to an exact string and followed by `ios.width() == 0`.

For negative zero, `showpos` must not replace or duplicate the negative sign. `showpoint` controls whether the zero mantissa contains an explicit locale decimal point on non-AIX targets. `uppercase` changes `0x`/`p` to `0X`/`P`. The custom locale changes the mantissa decimal separator to `;` while leaving the exponent marker and sign conventions intact.

`test2()` is compiled only for x87 80-bit `long double` targets on Apple, glibc, or MinGW-style environments. It documents that the expected strings assume the nibble alignment used by those runtimes, not the alternate normalization used by FreeBSD. Within that guarded block, it repeats the same core formatting matrix for `1234567890.125L`, expecting spellings like `0x9.32c05a44p+27` and localized variants like `0x9;32c05a44p+27`.

## Dependencies

- Standard library headers: `<locale>`, `<ios>`, `<cassert>`, `<streambuf>`, and `<cmath>`.
- libc++ test support headers: `"test_macros.h"` and `"test_iterators.h"`.
- Lit/test configuration macros: `TEST_HAS_GLIBC`, `TEST_LONG_DOUBLE_IS_80_BIT`, `__APPLE__`, `__MINGW32__`, and `_AIX`.
- The test has `XFAIL: win32-broken-printf-a-precision`, signaling a known failure mode on configurations with broken `%a` precision behavior.
- It depends on the active C/library hexfloat formatting conventions because the expected long-double strings are exact.

## Integration Points

The file sits in the `locale.nm.put/facet.num.put.members` suite and targets the `long double` overload of `num_put::put`. It exercises libc++'s bridge between iostream format flags and the low-level hexadecimal floating formatting path, including locale substitution of the decimal point after conversion.

The custom locale integration verifies that `num_put` consults `numpunct<char>` for decimal-point replacement in hexfloat output. The width and alignment checks integrate with generic `ios_base` state handling: `num_put` must consume the field width exactly once and reset it afterward. The `cpp17_output_iterator` path checks that the facet writes through an arbitrary conforming output iterator.

## Risks

- Hexadecimal `long double` formatting is not unique across C libraries and ABIs. The guarded `test2()` block intentionally excludes known alternate normalizations, but new targets with different 80-bit formatting conventions may need additional guards.
- The expected negative-zero strings rely on preserving the sign bit through formatting. Implementations that normalize `-0.0L` to `0` would fail broadly.
- Precision in hexfloat is subtle: this test expects precision changes not to alter the selected exact output for the covered values. Refactors that route through decimal floating formatting or mishandle `%a` precision can regress this.
- Padding for `std::internal` must occur after the sign or after the `0x`/`0X` prefix depending on the formatted value. The many exact width-25 expectations catch small placement mistakes.
- The `_AIX` suffix and padding macros show that platform-specific C library behavior already affects expected output; changes to platform formatting libraries can produce test churn without a libc++ source change.

## Test/Build Signals

- A passing run executes `test1()` on all supported configurations and `test2()` only when the preprocessor guard admits the target, then returns `0`.
- Failures appear as assertion mismatches in exact hexfloat strings, localized decimal separators, uppercase markers, padding placement, or `ios.width()` reset.
- The `XFAIL` annotation means the lit suite expects failure on `win32-broken-printf-a-precision` configurations.
- Strong regression signals include loss of negative-zero sign, ignored custom decimal point, incorrect `showpoint` suffix, incorrect uppercase `0X`/`P`, and nonzero `ios.width()` after `num_put::put`.
