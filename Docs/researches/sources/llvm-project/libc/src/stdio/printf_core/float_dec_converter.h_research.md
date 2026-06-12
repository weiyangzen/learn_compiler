# Research: sources/llvm-project/libc/src/stdio/printf_core/float_dec_converter.h

## Purpose

`float_dec_converter.h` implements the full decimal floating-point formatting path for printf `%f`, `%e`, and `%g` style conversions. It is the high-precision Ryū-style converter used when decimal float support is enabled and the limited converter is not selected.

## Important APIs/data structures

Important APIs and data structures include `convert_float_decimal()`, `convert_float_dec_exp()`, `convert_float_dec_auto()`, their typed helpers, `get_round_direction()`, `PaddingWriter`, `FloatWriter`, `DecimalString`, `ExponentString`, `BLOCK_SIZE`, and `MAX_BLOCK`. The code works from `FormatSection` fields and writes through `Writer<write_mode>`.

## Control flow

The converter unwraps the `FormatSection` raw floating value into `FPBits`, handles infinities and NaNs through `convert_inf_nan()`, computes decimal digit blocks, applies rounding according to the current floating-point rounding mode, and emits either fixed, exponent, or automatic notation. `FloatWriter` buffers blocks, inserts decimal points and zero padding, and delegates final bytes to the printf writer.

## Dependencies

It depends on FP bit utilities, rounding mode helpers, big integer support, float-to-string helpers, integer formatting, ctype helpers, printf converter utilities, printf core structures, the inf/nan converter, and the writer abstraction.

## Integration points

This file plugs into printf conversion dispatch for `%f`, `%F`, `%e`, `%E`, `%g`, and `%G`. It shares sign, width, precision, alternate-form, and left-justification semantics with the rest of `printf_core` through `FormatSection` and `Writer`.

## Risks

The main risks are rounding-boundary errors, denormal and long-double representation differences, precision trimming in `%g`, output block carry propagation, and mismatches between counted output length and bytes actually written. Any change here has broad user-visible formatting impact.

## Test/build signals

Build signals are successful compilation of printf targets with float support and long-double variants. Test signals include exact decimal output for normal, subnormal, zero, infinity, NaN, alternate form, width, precision, `%g` trimming, and all supported rounding modes.
