# Research: sources/llvm-project/libc/src/stdio/vsnprintf.h

## Purpose

`vsnprintf.h` declares the libc stdio entrypoint `vsnprintf(char *__restrict buffer, size_t buffsz, const char *__restrict format, va_list vlist)`. It also declares modular helper `__vsnprintf_modular`.

## Important APIs/data structures

The important API is `vsnprintf(char *__restrict buffer, size_t buffsz, const char *__restrict format, va_list vlist)` in `LIBC_NAMESPACE_DECL`, with the signature exposed by this implementation header.

## Control flow

This header contains no runtime control flow. It provides the declaration used by implementation files, CMake targets, and other libc internals that call the entrypoint directly.

## Dependencies

libc config macros, `stdarg.h`, and `size_t`.

## Integration points

It is implemented by `vsnprintf.cpp` and `vsnprintf_modular.cpp`, both backed by printf-core string output.

## Risks

Risks are ABI/signature drift from the public stdio declaration, missing required type includes, and namespace/export mismatches with the implementation file.

## Test/build signals

Build signals are successful compilation of the corresponding implementation and any internal callers. Test signals include public and modular symbol linkage.
