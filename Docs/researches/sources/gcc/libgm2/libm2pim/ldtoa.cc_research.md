# Research: sources/gcc/libgm2/libm2pim/ldtoa.cc

## Purpose
This file provides the `long double` analogue of `dtoa.cc`: parsing text into `long double` and formatting `long double` into a digit string plus separate sign and decimal-point metadata.

## Important APIs/Data Structures
The exported APIs are `strtold` and `ldtoa`. The file reuses the same `Mode { maxsignicant, decimaldigits }` enum as the double formatter and imports helper routines from `dtoa.cc` through `IMPORT(dtoa, calcmaxsig)`, `IMPORT(dtoa, calcdecimal)`, and `IMPORT(dtoa, calcsign)`. `MAX_FP_DIGITS` again bounds the fixed-decimal output buffer.

## Control Flow
`strtold` initializes `errno`, prefers libc `strtold` when `HAVE_STRTOLD` is available, and otherwise falls back to `strtod` followed by a cast to `long double`. `ldtoa` then formats the value with `snprintf` using `%LE`, strips sign and decimal-point metadata through the imported dtoa helpers, and returns a heap-allocated digit buffer. The two formatting modes mirror the double implementation: one path preserves a requested number of significant digits, the other truncates according to digits after the decimal point.

## Dependencies
The file depends on `config.h`, `m2rts.h`, standard headers for strings, stdio, stdlib, and errno, and on the helper ABI exported from `dtoa.cc`. It also depends on platform support for `long double` formatting via `snprintf`, even when `strtold` itself is absent.

## Integration Points
This file is tightly integrated with `dtoa.cc`; it intentionally avoids duplicating the string normalization helpers and instead imports them by symbol. It also participates in gm2 runtime registration under the `"ldtoa"` module name, making it the long-double formatting service inside libm2pim.

## Risks
The fallback parse path loses precision because it demotes parsing to `strtod` before casting back to `long double`. Formatting precision is bounded by the same fixed buffer scheme used for doubles, which may underspecify very wide `long double` implementations. Because the helper contract is shared with `dtoa.cc`, any change in the imported helper semantics would affect this file immediately. Like `dtoa.cc`, the returned strings are heap-allocated with no paired free helper in this source.

## Test/Build Signals
Successful build requires both the imported dtoa helper symbols and a libc/toolchain that accepts the `%LE` formatting path. Runtime validation should cover targets with and without `HAVE_STRTOLD`, verify sign and decimal-point calculations, and compare precision against known `long double` edge cases. No file-local tests are present beyond module registration.
