# Research: sources/llvm-project/libc/src/stdio/sscanf.cpp

## Purpose

`sscanf.cpp` implements the public `sscanf` entrypoint for formatted input from a NUL-terminated string.

## Important APIs/data structures

The main API is `LLVM_LIBC_FUNCTION(int, sscanf, (const char *, const char *, ...))`. It uses `internal::ArgList`, `scanf_core::StringReader`, and `scanf_core::scanf_main()`.

## Control flow

The function builds an `ArgList` from variadic arguments, constructs a string reader over the input with maximum size, runs the scanf core, and maps internal `-1` to the public `EOF` macro.

## Dependencies

Dependencies include `sscanf.h`, limits, argument-list support, scanf main, string reader, stdio macros, `FILE` type declarations, and varargs.

## Integration points

It integrates public string scanning with the shared scanf parser/converter pipeline.

## Risks

Risks include `va_list` handling, treating NUL as input end, assignment-count semantics on matching failure, and EOF mapping limited to `-1`.

## Test/build signals

Build signals are `sscanf` target compilation. Test signals include string parsing, assignment counts, suppressed assignments, matching failures, and EOF-equivalent behavior.
