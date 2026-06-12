# Research: sources/llvm-project/libc/src/stdio/sscanf.h

## Purpose

`sscanf.h` declares the libc stdio entrypoint `sscanf(const char *__restrict buffer, const char *__restrict format, ...)`. It declares formatted input from a string.

## Important APIs/data structures

The important API is `sscanf(const char *__restrict buffer, const char *__restrict format, ...)` in `LIBC_NAMESPACE_DECL`, with the signature exposed by this implementation header.

## Control flow

This header contains no runtime control flow. It provides the declaration used by implementation files, CMake targets, and other libc internals that call the entrypoint directly.

## Dependencies

libc config macros.

## Integration points

It is implemented by `sscanf.cpp` and backed by `scanf_core::StringReader`.

## Risks

Risks are ABI/signature drift from the public stdio declaration, missing required type includes, and namespace/export mismatches with the implementation file.

## Test/build signals

Build signals are successful compilation of the corresponding implementation and any internal callers. Test signals include public symbol linkage and declaration compatibility.
