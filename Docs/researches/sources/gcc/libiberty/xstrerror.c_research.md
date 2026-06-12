# Research: sources/gcc/libiberty/xstrerror.c

## Purpose
Wraps `strerror` so callers always receive a non-null printable string, even for undocumented or out-of-range errno values.

## Important APIs/Data Structures
Public API: `char *xstrerror (int errnum)`. Important local data is the static fallback buffer `xstrerror_buf`.

## Control Flow
On VMS the function uses a varargs `strerror` form and passes the paired VMS error state. On other hosts it simply calls `strerror(errnum)`. If the returned pointer is null, it formats `"undocumented error #<n>"` into the static buffer and returns that instead.

## Dependencies
Includes `stdio.h`, `config.h`, and `libiberty.h`, with VMS-specific `errno.h` handling and declaration overrides.

## Integration Points
This helper is used by tests and utilities, such as `test-expandargv.c` and `test-pexecute.c`, that want to print robust diagnostics regardless of host libc quirks.

## Risks
The fallback buffer is static and reused across calls, so results are not thread-safe. VMS handling is intentionally specialized and depends on matching the runtime library's expectations for `strerror`.

## Test/Build Signals
Indirect test coverage exists because multiple testsuite programs use `xstrerror` in their fatal diagnostics. There is no dedicated stand-alone harness in this file.
