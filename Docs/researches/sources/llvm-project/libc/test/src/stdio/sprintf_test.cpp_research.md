# Research: sources/llvm-project/libc/test/src/stdio/sprintf_test.cpp

## Purpose
This large test file is the main shared printf-formatting coverage for `LIBC_NAMESPACE::sprintf`. It validates ordinary text, percent, character, string, integer, hexadecimal, binary, pointer, octal, floating-point, strerror, `%n`, positional arguments, and wide-character/string conversions.

## Important APIs/data structures
The primary API is `sprintf(char *, const char *, ...)`. Support includes `LIBC_NAMESPACE::fputil::FPBits` for special floating values, `ForceRoundingMode` and `RoundingMode` for rounding-sensitive cases, `wint_t` and wchar macros for wide conversions, and errno-aware test fixtures. Fixed-size character buffers are the main output data structure.

## Control flow
Each `TEST` formats one or more values into a stack buffer, compares the return count against the expected number of characters, and checks the resulting C string. Early tests cover literals and scalar conversions. Integer sections exercise flags, width, precision, signs, alternate forms, dynamic widths, and length variants. Floating sections cover hexadecimal, fixed, exponent, and automatic formats for normal values, extremes, infinities, NaNs, and long doubles. Later tests cover `%m`-style strerror output, `%n` writes, positional index parsing, and wide character/string conversions.

## Dependencies
The file depends on `src/stdio/sprintf.h`, LLVM libc configuration macros, floating-point support, rounding test utilities, errno checking infrastructure, wide-character type/macro headers, and standard integer format support from `<inttypes.h>`.

## Integration points
Because the vprintf, snprintf, vsnprintf, vasprintf, and file printf tests rely on the same formatter internals, this file is the deepest behavioral baseline for printf-family formatting. It integrates conversion parsing, numeric formatting, floating-point rounding, locale-independent spelling, buffer writing, and argument length handling.

## Risks
The breadth of cases makes this file sensitive to architecture, long-double representation, rounding-mode support, and optional formatting extensions. Some sections depend on exact spelling for special values and errno strings, which can vary if implementation policy changes.

## Test/build signals
Passing `LlvmLibcSPrintfTest` and `LlvmLibcSprintfTest` cases is a strong signal that shared printf conversion logic is stable. Failures here are likely to affect multiple public printf-family APIs, not only `sprintf`.
