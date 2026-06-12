# Research: sources/llvm-project/libc/src/stdio/vfscanf.h

## Purpose

`vfscanf.h` declares the libc stdio entrypoint `vfscanf(::FILE *__restrict stream, const char *__restrict format, va_list vlist)`. It declares formatted input from an arbitrary stream using an existing `va_list`.

## Important APIs/data structures

The important API is `vfscanf(::FILE *__restrict stream, const char *__restrict format, va_list vlist)` in `LIBC_NAMESPACE_DECL`, with the signature exposed by this implementation header.

## Control flow

This header contains no runtime control flow. It provides the declaration used by implementation files, CMake targets, and other libc internals that call the entrypoint directly.

## Dependencies

`FILE` type declarations, libc config macros, and `stdarg.h`.

## Integration points

It is backed by `scanf_core/vfscanf_internal.h` in implementation files outside this report set.

## Risks

Risks are ABI/signature drift from the public stdio declaration, missing required type includes, and namespace/export mismatches with the implementation file.

## Test/build signals

Build signals are successful compilation of the corresponding implementation and any internal callers. Test signals include stream scanning, EOF/error handling, and declaration compatibility.
