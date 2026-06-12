# Research: sources/llvm-project/libc/src/stdio/putc.h

## Purpose

`putc.h` declares the libc stdio entrypoint `putc(int c, ::FILE *stream)`. It is the single-character stream output declaration.

## Important APIs/data structures

The important API is `putc(int c, ::FILE *stream)` in `LIBC_NAMESPACE_DECL`, with the signature exposed by this implementation header.

## Control flow

This header contains no runtime control flow. It provides the declaration used by implementation files, CMake targets, and other libc internals that call the entrypoint directly.

## Dependencies

`FILE` type declarations and libc config macros.

## Integration points

It integrates with stream-output implementations that operate on `FILE *` and with public stdio declarations.

## Risks

Risks are ABI/signature drift from the public stdio declaration, missing required type includes, and namespace/export mismatches with the implementation file.

## Test/build signals

Build signals are successful compilation of the corresponding implementation and any internal callers. Test signals include writing one byte, EOF/error behavior, and stream buffering interactions.
