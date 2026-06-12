# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.spec/formatter.floating_point.pass.cpp

## Purpose
This large test validates `std::formatter` specializations for floating-point types: `float`, `double`, and `long double`.

## Important APIs/Data Structures
The tested APIs are `std::formatter<ArithmeticT, CharT>::parse` and `format`. Expected output is produced directly or via `std::to_chars` for default and high-precision cases. The file covers presentation types `a/A`, `e/E`, `f/F`, `g/G`, locale-prefixed variants, fill/alignment/width, zero padding, infinities, NaNs, and precision stress cases around 20,000 digits.

## Control Flow
Generic helpers parse specs, verify parse return positions, format values, and compare against expected strings. Specialized helpers build large expected buffers for each presentation and alignment variant. `test_float_type` runs boundary finite values, infinities, NaNs, and special precision cases for each arithmetic type and character type.

## Dependencies
The file includes `<format>`, `<algorithm>`, `<array>`, `<cassert>`, `<cctype>`, `<cmath>`, `<charconv>`, `<concepts>`, `<iterator>`, `<memory>`, `<string>`, `<type_traits>`, plus `test_format_context.h`, `test_macros.h`, and `make_string.h`. It XFAILs when floating `to_chars` availability is missing.

## Integration Points
Floating formatting relies on `<charconv>` conversion support and is used by the general `std::format` APIs. Locale-aware presentation paths are conditionally included when localization is available.

## Risks
Floating formatting is highly sensitive to platform `to_chars`, long double representation, signbit handling for zero/NaN, and large precision performance. Locale variants must not alter non-localized expectations except where specified.

## Test/Build Signals
Success is runtime assertion success for `char` and optional `wchar_t`. Known unsupported signal is `XFAIL: availability-fp_to_chars-missing`; long-double special precision coverage is intentionally limited.
