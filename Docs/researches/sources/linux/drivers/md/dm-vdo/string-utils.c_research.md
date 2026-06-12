# Research: sources/linux/drivers/md/dm-vdo/string-utils.c

## Purpose
`string-utils.c` implements a bounded append helper for building formatted strings in an existing buffer.

## Important APIs/Data Structures
The sole function is `vdo_append_to_buffer(char *buffer, char *buf_end, const char *fmt, ...)`. It uses `va_list` and `vsnprintf()` to append formatted text and returns the new write pointer.

## Control Flow
The function starts varargs, calls `vsnprintf()` with the remaining buffer size (`buf_end - buffer`), and advances the pointer by the number of bytes written. If the formatted output would not fit, it returns `buf_end` to mark the buffer full. It then ends varargs and returns the updated pointer.

## Dependencies
It includes `string-utils.h`, which brings in kernel string/formatting declarations and the `__printf` annotation on the prototype.

## Integration Points
Callers can repeatedly pass the returned pointer back into `vdo_append_to_buffer()` to compose status, configuration, or diagnostic strings without manually recalculating remaining capacity.

## Risks
The helper assumes `buffer <= buf_end`; invalid pointer ordering produces a bogus size. Once full, subsequent calls with `buffer == buf_end` rely on `vsnprintf()` with size zero behavior and keep returning `buf_end`. The function truncates silently; callers that need to detect truncation must compare the returned pointer with `buf_end`.

## Test/Build Signals
Tests should cover exact fit, truncation, multiple appends, zero remaining space, and format-string type checking through the header's `__printf(3, 4)` annotation.
