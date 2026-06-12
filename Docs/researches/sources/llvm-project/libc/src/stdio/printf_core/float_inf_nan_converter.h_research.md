# Research: sources/llvm-project/libc/src/stdio/printf_core/float_inf_nan_converter.h

## Purpose

`float_inf_nan_converter.h` formats non-finite floating-point values for printf. It handles sign flags, case selection, width padding, and the distinction between infinity and NaN.

## Important APIs/data structures

The main API is `convert_inf_nan(Writer<write_mode> *, const FormatSection &)`. It uses `FPBits` to inspect sign and mantissa, `FormatFlags` for sign and justification, and `Writer` for output.

## Control flow

The converter extracts the sign and mantissa from `double` or `long double`, chooses a sign character from the value and flags, calculates padding for the three-letter payload, writes left padding when right-justified, emits `inf`/`INF` or `nan`/`NAN`, and writes right padding for left justification.

## Dependencies

Dependencies are `FPBits`, ctype helpers, printf converter utilities, core structs, and the writer. It also accommodates the double-double long-double configuration through `UInt128` storage.

## Integration points

Decimal and hexadecimal float converters delegate here before normal finite-number formatting. It keeps non-finite behavior consistent across `%f`, `%e`, `%g`, and `%a` families.

## Risks

Risks include assuming mantissa zero means infinity, representation-specific long-double behavior, and sign/padding order mismatches with the rest of printf.

## Test/build signals

Build signals are float-enabled printf builds. Test signals include positive and negative infinity, NaN, uppercase conversions, `+` and space flags, left/right justification, and minimum width.
