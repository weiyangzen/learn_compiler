# Research: sources/llvm-project/libc/src/time/time_utils.h

## Purpose
Declares and inlines shared time helpers for mktime/gmtime/localtime/asctime and for reading `struct tm` fields in formatter code.

## Important APIs/Data Structures
Exports `mktime_internal`, `update_from_seconds`, `out_of_range`, `invalid_value`, `asctime`, `gmtime_internal`, `localtime_internal`, `localtime`, leap-year helpers, and `TMReader` string/numeric accessors.

## Control Flow
Inline wrappers validate inputs, set `libc_errno` on invalid or overflow cases, call `update_from_seconds` for calendar decomposition, and expose `TMReader` methods for names, ISO week/year, AM/PM, epoch, and timezone placeholders.

## Dependencies
Direct includes are `hdr/stdint_proxy.h`, `hdr/types/size_t.h`, `hdr/types/struct_tm.h`, `hdr/types/time_t.h`, `src/__support/CPP/optional.h`, `src/__support/CPP/string_view.h`, `src/__support/common.h`, `src/__support/libc_errno.h` and additional local headers.

## Integration Points
Integrated by nearby libc entrypoints and build targets that include `sources/llvm-project/libc/src/time/time_utils.h`; callers rely on the declared namespace/API contract rather than a standalone executable.

## Risks
`localtime` uses a static `tm`, timezone database support is TODO, and `TMReader` deliberately does not normalize impossible dates.

## Test/Build Signals
Build signals are successful compilation of targets including `sources/llvm-project/libc/src/time/time_utils.h` and focused libc tests that exercise the covered API paths and edge cases.
