# Research: sources/llvm-project/libc/src/stdio/ungetc.h

## Purpose

`ungetc.h` declares the libc stdio entrypoint `ungetc(int c, ::FILE *stream)`. It declares pushback of one character onto a stream.

## Important APIs/data structures

The important API is `ungetc(int c, ::FILE *stream)` in `LIBC_NAMESPACE_DECL`, with the signature exposed by this implementation header.

## Control flow

This header contains no runtime control flow. It provides the declaration used by implementation files, CMake targets, and other libc internals that call the entrypoint directly.

## Dependencies

`FILE` type declarations and libc config macros.

## Integration points

It integrates with stream readers, including scanf stream rollback in `vfscanf_internal.h`.

## Risks

Risks are ABI/signature drift from the public stdio declaration, missing required type includes, and namespace/export mismatches with the implementation file.

## Test/build signals

Build signals are successful compilation of the corresponding implementation and any internal callers. Test signals include successful one-character pushback, EOF behavior, and interaction with subsequent reads.
