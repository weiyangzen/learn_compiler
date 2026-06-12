# Research: sources/llvm-project/libc/src/stdio/vsscanf.h

## Purpose

`vsscanf.h` declares the libc stdio entrypoint `vsscanf(const char *s, const char *format, va_list vlist)`. It declares formatted input from a string using an existing `va_list`.

## Important APIs/data structures

The important API is `vsscanf(const char *s, const char *format, va_list vlist)` in `LIBC_NAMESPACE_DECL`, with the signature exposed by this implementation header.

## Control flow

This header contains no runtime control flow. It provides the declaration used by implementation files, CMake targets, and other libc internals that call the entrypoint directly.

## Dependencies

libc config macros and `stdarg.h`.

## Integration points

It is implemented by `vsscanf.cpp` and backed by `scanf_core::StringReader`.

## Risks

Risks are ABI/signature drift from the public stdio declaration, missing required type includes, and namespace/export mismatches with the implementation file.

## Test/build signals

Build signals are successful compilation of the corresponding implementation and any internal callers. Test signals include public symbol linkage and declaration compatibility.
