# Research: sources/llvm-project/libc/src/time/strftime_core/composite_converter.h

## Purpose
Builds composite strftime conversions such as `%c`, `%D`, `%F`, `%r`, `%R`, `%T`, `%x`, and `%X` out of numeric and string sub-conversions.

## Important APIs/Data Structures
Helpers include `get_specific_int_format()`, `convert_date_us()`, `convert_date_iso()`, `convert_time_am_pm()`, `convert_time_minute()`, `convert_time_second()`, `convert_full_date_time()`, and `convert_composite()`.

## Control Flow
Composite helpers derive child `FormatSection` values, adjust first-field padding for trailing fixed-width text, then write delimiters and converted subfields through the shared writer. `%c` writes weekday/month strings plus day, `%T`, and year.

## Dependencies
Direct includes are `hdr/types/struct_tm.h`, `src/__support/CPP/string_view.h`, `src/__support/macros/config.h`, `src/stdio/printf_core/writer.h`, `src/time/strftime_core/core_structs.h`, `src/time/strftime_core/num_converter.h`, `src/time/strftime_core/str_converter.h`, `src/time/time_constants.h` and additional local headers.

## Integration Points
Integrated by nearby libc entrypoints and build targets that include `sources/llvm-project/libc/src/time/strftime_core/composite_converter.h`; callers rely on the declared namespace/API contract rather than a standalone executable.

## Risks
Padding width is only allocated to leading child conversions by design. Invalid tm string fields in `%c` depend on `unwrap_opt()` behavior, and locale-specific composites are currently hard-coded default-locale patterns.

## Test/Build Signals
Build signals are successful compilation of targets including `sources/llvm-project/libc/src/time/strftime_core/composite_converter.h` and focused libc tests that exercise the covered API paths and edge cases.
