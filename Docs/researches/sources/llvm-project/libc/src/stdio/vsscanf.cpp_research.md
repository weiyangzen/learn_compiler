# Research: sources/llvm-project/libc/src/stdio/vsscanf.cpp

## Purpose

`vsscanf.cpp` implements the public `vsscanf` entrypoint for formatted input from a string using an existing `va_list`.

## Important APIs/data structures

The main API is `LLVM_LIBC_FUNCTION(int, vsscanf, (const char *, const char *, va_list))`. It uses `internal::ArgList`, `scanf_core::StringReader`, and `scanf_core::scanf_main()`.

## Control flow

The function wraps the supplied `va_list`, constructs a string reader over the input buffer, runs the scanf core, and maps internal `-1` to public `EOF`.

## Dependencies

Dependencies include `vsscanf.h`, stdio macros, limits, argument-list support, scanf main, string reader, and `stdarg.h`.

## Integration points

It integrates public `va_list` string scanning with the shared scanf parser/converter implementation.

## Risks

Risks include `va_list` ownership/copy assumptions, NUL-terminated input expectations, and assignment-count versus EOF behavior.

## Test/build signals

Build signals are `vsscanf` target compilation. Test signals include parity with `sscanf`, assignment counts, suppression, matching failure, and EOF mapping.
