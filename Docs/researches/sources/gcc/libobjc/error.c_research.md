# Research: sources/gcc/libobjc/error.c

## Purpose
`error.c` centralizes unrecoverable runtime failure reporting. It provides a single abort helper so low-level runtime code can emit a formatted diagnostic before terminating.

## Important APIs/Data Structures
The only exported symbol is `_objc_abort(const char *fmt, ...)`, declared `noreturn` in `objc-private/error.h`. It uses standard `va_list` handling and `vfprintf(stderr, ...)` before calling `abort()`.

## Control Flow
Callers pass a format string and arguments; `_objc_abort` initializes the variadic list, writes the message to `stderr`, and immediately aborts the process. No cleanup or recovery path exists.

## Dependencies
The implementation depends on `objc-private/common.h`, `objc-private/error.h`, and the C library headers `<stdlib.h>`, `<stdio.h>`, and `<stdarg.h>`. There are no runtime-private data structures beyond the variadic argument list.

## Integration Points
Many listed files rely on this helper for hard failures, notably `encoding.c`, `init.c`, and `objc-foreach.c`. The public effect is that malformed metadata or illegal runtime states tend to surface as process aborts with a diagnostic emitted from this file.

## Risks
Because `_objc_abort` is the default failure strategy for several metadata-parsing paths, non-fatal inconsistencies can still become process-wide crashes. The function also does not append a newline or flush explicitly, so message formatting quality depends on callers and the stdio state at crash time.

## Test/Build Signals
Build verification is trivial: successful linkage requires one definition of `_objc_abort`. Runtime verification is indirect and negative: any path that reaches this symbol indicates an invariant failure elsewhere in the runtime.
