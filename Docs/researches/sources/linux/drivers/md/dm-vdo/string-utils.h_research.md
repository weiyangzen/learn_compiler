# Research: sources/linux/drivers/md/dm-vdo/string-utils.h

## Purpose
`string-utils.h` declares small VDO string helpers: boolean-to-string conversion and bounded formatted appending.

## Important APIs/Data Structures
`vdo_bool_to_string(bool value)` returns `"true"` or `"false"`. `vdo_append_to_buffer()` appends formatted output to a caller-supplied `[buffer, buf_end)` range and is annotated with `__printf(3, 4)` for compile-time format checking.

## Control Flow
The inline boolean helper is a simple conditional expression. The append helper is implemented in `string-utils.c`; callers typically thread its returned pointer through repeated append calls.

## Dependencies
The header includes Linux kernel string and formatting support via `<linux/kernel.h>` and `<linux/string.h>`.

## Integration Points
Diagnostic and dump code uses `vdo_bool_to_string()` for stable textual booleans. Any code assembling strings into fixed buffers can use `vdo_append_to_buffer()` rather than open-coding `snprintf()` pointer arithmetic.

## Risks
The append API exposes raw pointers, so callers are responsible for valid bounds and lifetime. The helper's truncation behavior returns `buf_end`, but the interface does not return the number of omitted bytes.

## Test/Build Signals
Builds should catch format-argument mismatches through `__printf`. Unit tests should validate boolean strings and append-pointer behavior at buffer boundaries.
