# Research: sources/llvm-project/libc/test/src/__support/wchar/string_converter_test.cpp

## Purpose
Tests `StringConverter` for stateful UTF-8/UTF-32 conversion, source and destination limits, invalid sequence handling, and continuation across converter instances.

## Important APIs/Data Structures
Uses `internal::StringConverter<char8_t>`, `internal::StringConverter<char32_t>`, `internal::mbstate`, `ErrorOr`-style return values, `getSourceIndex`, and errno values such as `EILSEQ`.

## Control Flow
On Windows the file currently contains a placeholder pass because 16-bit `wchar_t` is unsupported. Other platforms test UTF-8-to-32 and UTF-32-to-8 pops, partial reads, invalid UTF-32/UTF-8 errors, no-space-before-invalid behavior, multiple converters sharing `mbstate`, and destination limits.

## Dependencies
Includes errno macros, `char32_t`/`char8_t` type headers, `error_or.h`, OS property macros, `mbstate.h`, `string_converter.h`, and the unit-test framework.

## Integration Points
Validates the reusable conversion engine likely consumed by multibyte/wide-character libc entry points.

## Risks
Stateful partial conversion is subtle: source indexes must reflect consumed units, errors must distinguish invalid data from output exhaustion, and handoff between converters must not lose `mbstate`.

## Test/Build Signals
Passing signal is exact produced code units, exact source indexes, and expected error values across normal, partial, and invalid paths.
