# Research: sources/llvm-project/libc/src/stdio/sprintf.h

## Purpose

`sprintf.h` declares the libc stdio entrypoint `sprintf(char *__restrict buffer, const char *__restrict format, ...)`. It also declares the modular helper `__sprintf_modular`.

## Important APIs/data structures

The important API is `sprintf(char *__restrict buffer, const char *__restrict format, ...)` in `LIBC_NAMESPACE_DECL`, with the signature exposed by this implementation header.

## Control flow

This header contains no runtime control flow. It provides the declaration used by implementation files, CMake targets, and other libc internals that call the entrypoint directly.

## Dependencies

libc config macros.

## Integration points

It is implemented by `sprintf.cpp` and `sprintf_modular.cpp`, both backed by printf-core string output.

## Risks

Risks are ABI/signature drift from the public stdio declaration, missing required type includes, and namespace/export mismatches with the implementation file.

## Test/build signals

Build signals are successful compilation of the corresponding implementation and any internal callers. Test signals include public and modular symbol linkage.
