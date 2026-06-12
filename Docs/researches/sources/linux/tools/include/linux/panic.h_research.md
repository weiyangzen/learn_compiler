# Research: sources/linux/tools/include/linux/panic.h

## Purpose
Implements a userspace `panic` helper for tools code.

## Important APIs/data structures
`panic(const char *fmt, ...)`.

## Control flow
Formats the message to `stderr` with `vfprintf`, ends the varargs list, and exits the process with status `-1`.

## Dependencies
Includes `stdarg.h`, `stdio.h`, and `stdlib.h`.

## Integration points
Used by `linux/kernel.h` and any tools code that expects kernel-style fatal error reporting.

## Risks
The function terminates the whole process and does not append a newline unless the format provides one. Exit status mapping of `-1` is platform dependent.

## Test/build signals
Death tests can assert output and nonzero exit behavior; normal unit tests should avoid calling it directly without process isolation.
