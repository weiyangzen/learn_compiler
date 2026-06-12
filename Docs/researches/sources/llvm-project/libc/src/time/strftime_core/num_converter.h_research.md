# Research: sources/llvm-project/libc/src/time/strftime_core/num_converter.h

## Purpose
Formats numeric strftime conversions from `struct tm`, including calendar fields, week numbers, ISO year/week values, epoch seconds, and timezone offset placeholder data.

## Important APIs/Data Structures
`IntFormatSection` carries absolute number, sign, width, and padding character. `get_int_format()` maps conversion bytes to numbers through `time_utils::TMReader`; `write_padded_int()` serializes via `IntegerToString<uintmax_t>`; `convert_int()` combines both.

## Control Flow
The switch computes a raw signed value and default width, applies flag-selected padding and signs, overrides width from `FormatSection::min_width`, then writes sign, padding, and digits in order.

## Dependencies
Direct includes are `hdr/types/struct_tm.h`, `src/__support/CPP/string_view.h`, `src/__support/integer_to_string.h`, `src/__support/macros/config.h`, `src/stdio/printf_core/writer.h`, `src/time/strftime_core/core_structs.h`, `src/time/time_constants.h`, `src/time/time_utils.h`.

## Integration Points
Integrated by nearby libc entrypoints and build targets that include `sources/llvm-project/libc/src/time/strftime_core/num_converter.h`; callers rely on the declared namespace/API contract rather than a standalone executable.

## Risks
`-raw_num` can be sensitive at signed minimum values. Locale modifiers are TODO, and `%s` relies on `mktime_internal` plus errno-style overflow handling.

## Test/Build Signals
Build signals are successful compilation of targets including `sources/llvm-project/libc/src/time/strftime_core/num_converter.h` and focused libc tests that exercise the covered API paths and edge cases.
