# Research: sources/llvm-project/libc/src/stdio/rename.h

## Purpose

`rename.h` declares the libc stdio entrypoint `rename(const char *oldpath, const char *newpath)`. It declares filesystem rename/move support.

## Important APIs/data structures

The important API is `rename(const char *oldpath, const char *newpath)` in `LIBC_NAMESPACE_DECL`, with the signature exposed by this implementation header.

## Control flow

This header contains no runtime control flow. It provides the declaration used by implementation files, CMake targets, and other libc internals that call the entrypoint directly.

## Dependencies

libc config macros.

## Integration points

It integrates with platform rename syscall wrappers and errno handling.

## Risks

Risks are ABI/signature drift from the public stdio declaration, missing required type includes, and namespace/export mismatches with the implementation file.

## Test/build signals

Build signals are successful compilation of the corresponding implementation and any internal callers. Test signals include successful rename, overwrite behavior where supported, invalid paths, cross-device errors, and errno propagation.
