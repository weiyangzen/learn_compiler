# Research: sources/gcc/libgm2/libm2pim/dtoa.cc

## Purpose
This file converts `double` values to and from ASCII in a shape convenient for the gm2 runtime. It provides parsing through `strtod` plus formatting helpers that separate sign and decimal-point position from the returned digit buffer.

## Important APIs/Data Structures
The exported APIs are `strtod`, `calcmaxsig`, `calcdecimal`, `calcsign`, and `dtoa`. The internal mode enum `Mode { maxsignicant, decimaldigits }` selects between significant-digit formatting and fixed-decimal formatting. `MAX_FP_DIGITS` caps the size of the fixed-decimal formatting buffer at 500 digits plus exponent room.

## Control Flow
`strtod` zeroes `errno` when available, calls libc `strtod`, and marks `*error` based on both parse completion and `errno`. `dtoa` formats the number into a temporary string using `snprintf` with `%E`, then normalizes that string in-place. `calcsign` strips a leading `-` and reports whether the value was negative. `calcmaxsig` and `calcdecimal` remove the decimal point and exponent marker, compute the decimal-point position as an integer, and in the fixed-decimal mode truncate the digit buffer at the requested precision. The caller receives a heap-allocated digit string and separate `decpt`/`sign` outputs.

## Dependencies
The implementation depends on `config.h`, `m2rts.h`, standard string/memory headers, `<stdlib.h>`, `<stdio.h>`, and optionally `<errno.h>`. Most of the functional body is gated under `HAVE_STRING_H`, so string support is effectively a compile-time prerequisite for the formatting APIs.

## Integration Points
This module is used by higher-level Modula-2 numeric libraries that want decimal digits and exponent position separated from sign handling. It registers itself with `m2pim_M2RTS_RegisterModule`, allowing the runtime to treat it like other libm2pim service modules.

## Risks
The returned strings are heap-allocated and must be freed by the caller, but the file does not provide a paired free API. The formatting logic depends on `snprintf` scientific-notation output and then rewrites that buffer manually, which is portable enough for common libc implementations but still relatively fragile. `calcmaxsig` and `calcdecimal` perform in-place `memmove` operations based on caller-provided sizes, so an unexpected format shape or bad `ndigits` value could truncate incorrectly. Precision is also capped by the fixed `MAX_FP_DIGITS` constant rather than by the target's actual floating-point capabilities.

## Test/Build Signals
The build signal is successful compilation of the string-enabled path and successful constructor registration into libm2pim. Runtime validation should cover exact integers, signed values, exponents, fixed-decimal truncation, and invalid input strings that leave trailing characters. The source does not define dedicated tests, so behavior has to be inferred from integration use.
