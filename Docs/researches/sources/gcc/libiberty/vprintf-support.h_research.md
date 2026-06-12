# Research: sources/gcc/libiberty/vprintf-support.h

## Purpose
Declares the shared buffer-size estimation helper used by allocation-based `printf` wrappers.

## Important APIs/Data Structures
Sole interface: `extern int libiberty_vprintf_buffer_size (const char *, va_list);`. There are no data structures or inline helpers.

## Control Flow
As a header, it contains no executable control flow; its entire job is to publish the estimator prototype.

## Dependencies
The declaration requires `va_list` to be visible before inclusion, so users must include `<stdarg.h>` themselves or indirectly through another header.

## Integration Points
Included by `vasprintf.c` and `xvasprintf.c`, and conceptually part of the formatting-support layer that sits under `vsnprintf`.

## Risks
Because the header does not include `<stdarg.h>` itself, include-order mistakes could trigger compile errors in new call sites. The prototype also exposes only a single `int`, so size estimation beyond `INT_MAX` is not representable.

## Test/Build Signals
The header's consumers in the listed files are the main build signal; there are no tests or generated declarations here.
