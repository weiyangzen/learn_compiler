# Research: sources/llvm-project/libcxx/include/__format/formatter_floating_point.h

## Purpose
This header implements formatter specializations for floating-point types. It converts floats to character buffers, adjusts representation for the requested presentation, applies locale-specific decimal/grouping behavior, and writes padded output.

## Important APIs/Data Structures
- `__formatter::__to_buffer` overloads wrap floating-point `std::to_chars` with optional `chars_format` and precision.
- `__traits<float>` and `__traits<double>` define stack-buffer and precision limits; `long double` currently uses the double path in formatting.
- `__float_buffer<Fp>` manages stack or heap storage for converted digits and tracks trailing zeros.
- `__float_result` records sign, integral/radix/exponent boundaries, and whether the value is non-finite.
- Numerous `__format_buffer_*` helpers normalize hex, scientific, fixed, and general output forms.
- `__format_floating_point`, `__formatter_floating_point<CharT>`, and `formatter<float/double/long double, CharT>` are the main formatting path and specializations.

## Control Flow
The formatter parses floating-point fields and validates them. Formatting obtains parsed specs, detects non-finite values, and otherwise calls `to_chars` into a managed buffer with the requested format/precision. Helper functions adjust decimal points, exponent case/sign width, hexadecimal prefixes, fixed/general trailing zeros, and alternate-form behavior. Locale-specific output can rewrite the radix point and insert grouping. Finally, the result is written with padding and optional trailing zeros.

## Dependencies
The header depends on algorithms, assertions, floating-point `to_chars`, integral `to_chars`, chars-format enums, format concepts, parse context, primary formatter, integral/output helpers, parser specs, iterator concepts, math traits, allocator, `errc`, conditional type traits, move utilities, and optional localization.

## Integration Points
`format_functions.h` includes this header for standard floating-point formatting. The output helpers provide padding and copying; integral helpers provide sign/grouping support patterns; locale-aware overloads pass locale through the context for `numpunct` data.

## Risks
Floating-point formatting has high conformance risk around precision, alternate form, negative zero, infinities/NaNs, exponent formatting, `long double` handling, and locale insertion. Heap fallback in `__float_buffer` must preserve exception safety and avoid leaks. `to_chars` availability and behavior are platform-sensitive.

## Test/Build Signals
Tests should cover all presentations (`a`, `A`, `e`, `E`, `f`, `F`, `g`, `G`, default), precision including zero and large precision, alternate form, signs, zero padding, infinities, NaNs, negative zero, locale decimal/grouping, wide-character output, `long double`, and fallback allocation paths.
