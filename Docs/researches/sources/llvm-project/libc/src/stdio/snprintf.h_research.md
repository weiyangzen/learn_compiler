# Research: sources/llvm-project/libc/src/stdio/snprintf.h

## Purpose

`snprintf.h` declares the libc stdio entrypoint `snprintf(char *__restrict buffer, size_t buffsz, const char *__restrict format, ...)`. It also declares the modular helper `__snprintf_modular`.

## Important APIs/data structures

The important API is `snprintf(char *__restrict buffer, size_t buffsz, const char *__restrict format, ...)` in `LIBC_NAMESPACE_DECL`, with the signature exposed by this implementation header.

## Control flow

This header contains no runtime control flow. It provides the declaration used by implementation files, CMake targets, and other libc internals that call the entrypoint directly.

## Dependencies

libc config macros and `size_t`.

## Integration points

It is implemented by `snprintf.cpp` and `snprintf_modular.cpp`, both backed by printf-core string output.

## Risks

Risks are ABI/signature drift from the public stdio declaration, missing required type includes, and namespace/export mismatches with the implementation file.

## Test/build signals

Build signals are successful compilation of the corresponding implementation and any internal callers. Test signals include public and modular symbol linkage.
