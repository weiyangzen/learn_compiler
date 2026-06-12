# Research: sources/llvm-project/libc/src/unistd/syscall.h

## Purpose
Provides the public/internal declaration surface for the LLVM libc `syscall` unistd entrypoint or helper.

## Important APIs/Data Structures
Declares `long __llvm_libc_syscall(long number, ...);` and includes `stdarg.h`.

## Control Flow
This header has no standalone runtime control flow; it supplies type includes, namespace wrapping, and a declaration that the corresponding platform implementation satisfies.

## Dependencies
Direct includes are `hdr/unistd_macros.h`, `src/__support/macros/config.h`, `stdarg.h`.

## Integration Points
Included by the matching implementation file and referenced from CMake entrypoint targets so the public libc symbol has a stable declaration.

## Risks
Signature drift between this declaration, public headers, and platform implementations would cause ABI or build failures. Type-header omissions can also break standalone target builds.

## Test/Build Signals
Build signals are successful compilation of the matching `syscall` entrypoint and header self-sufficiency through the listed includes.
