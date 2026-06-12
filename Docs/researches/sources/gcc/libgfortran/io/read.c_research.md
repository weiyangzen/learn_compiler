# Research: sources/gcc/libgfortran/io/read.c

## Purpose
Implements the low-level formatted input conversion layer for libgfortran. It converts fixed-width fields into integers, unsigned integers, logicals, characters, reals, and skipped fields while honoring blank control, decimal mode, scale factors, UTF-8, and floating-point rounding policy.

## Important APIs/Data Structures
- Scalar conversion/storage helpers: `set_integer`, `set_unsigned`, `si_max`, `us_max`, `convert_real`, `convert_infnan`.
- Formatted readers: `read_l`, `read_a`, `read_a_char4`, `read_decimal`, `read_decimal_unsigned`, `read_radix`, `read_f`, `read_x`.
- Internal helpers: `read_utf8`, `read_utf8_char1`, `read_utf8_char4`, `next_char`, `eat_leading_spaces`.
- `st_parameter_dt` carries field-level state such as blank mode, current unit, scale factor, pad behavior, and decimal status.
- `fnode` supplies parsed format descriptor data, especially width and precision.

## Control Flow
- Integer helpers (`set_integer`, `set_unsigned`) centralize writing a parsed numeric value into a destination buffer for all supported kind sizes, including special-case handling for 10/16/17-byte representations.
- `si_max` and `us_max` compute overflow thresholds used by integer readers.
- `convert_real` temporarily sets the floating-point rounding mode according to the unit's `round_status`, uses the correct `strto*` variant for the destination kind, restores the old rounding mode, and reports malformed input.
- `convert_infnan` handles explicit `INF`, `INFINITY`, and `NAN` tokens for all enabled real kinds.
- `read_l` reads a fixed-width logical field, trims leading blanks, accepts optional leading `.`, and stores true/false as integer 1/0.
- `read_a` and `read_a_char4` dispatch to UTF-8 or default byte readers and temporarily disable comma-shortening semantics while character fields are being read.
- `read_decimal`, `read_decimal_unsigned`, and `read_radix` read integer fields using width-limited buffers from `read_block_form`, honor blank interpretation (`BN`/`BZ`), detect overflow, and store the final value with the central helpers.
- `read_f` is the most complex numeric path. It normalizes a formatted floating field into a temporary C string, handling implicit decimal points, decimal-comma mode, blank semantics, exponent parsing, omitted exponent extensions, scale factors, and Infinity/NaN, then delegates the final numeric conversion to `convert_real` or `convert_infnan`.
- `read_x` consumes and discards characters for `X`/`TR` descriptors, but still updates size accounting, stream position, and EOR state.

## Dependencies
- `io.h` provides `st_parameter_dt`, numeric types, rounding enums, and helper prototypes.
- `fbuf.h` and `unix.h` provide `read_block_form`, `fbuf_getc`, stream movement, and raw record access.
- `format.h` provides `fnode` definitions and parsed descriptor content.
- `async.h` is included because this source lives inside the broader transfer subsystem, although the visible logic here is mostly synchronous.
- Relies on libc numeric conversion entry points and architecture-specific float128 helpers under many compile-time guards.

## Integration Points
- These functions are called from higher-level formatted transfer code and from list-directed parsing in `list_read.c`.
- The conversion helpers are the common numeric backend reused by list-directed readers to keep semantics aligned.
- Unit flags initialized by `open.c` directly influence read semantics here: encoding, decimal mode, blank mode, rounding mode, pad mode, and stream access.

## Risks
- Numeric parsing is heavily architecture- and kind-dependent; uncommon kind configurations (`10`, `16`, `17`) add fragile conditional paths.
- Rounding-mode manipulation in `convert_real` is process-level state unless carefully isolated by the runtime; threading and nested I/O could make this delicate.
- `read_f` performs manual normalization before calling libc conversion, so corner cases around blanks, exponent omission, decimal comma, and implicit decimals are easy regression points.
- Character handling must stay consistent between byte-oriented units, UTF-8 units, and kind-4 internal units, which multiplies edge cases.

## Test/Build Signals
- The file has dense compile-time specialization around `HAVE_GFC_REAL_*`, `HAVE_STRTOLD`, `GFC_REAL_16_IS_FLOAT128`, `POWER_IEEE128`, and related macros.
- Multiple exported helpers are declared in `io.h`, indicating reuse across other I/O paths and making this file part of the stable internal conversion contract.
- No tests were run here; meaningful validation would need formatted-read cases for every blank/decimal/round mode combination, Infinity/NaN parsing, overflow diagnostics, UTF-8 character fields, and uncommon real/integer kinds.
