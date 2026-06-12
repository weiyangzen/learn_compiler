# Research: sources/llvm-project/libc/src/unistd/readlinkat.h

## Purpose
Provides the public/internal declaration surface for the LLVM libc `readlinkat` unistd entrypoint or helper.

## Important APIs/Data Structures
Declares `ssize_t readlinkat(int fd, const char *path, char *buf, size_t bufsize);`.

## Control Flow
This header has no standalone runtime control flow; it supplies type includes, namespace wrapping, and a declaration that the corresponding platform implementation satisfies.

## Dependencies
Direct includes are `hdr/types/size_t.h`, `hdr/types/ssize_t.h`, `hdr/unistd_macros.h`, `src/__support/macros/config.h`.

## Integration Points
Included by the matching implementation file and referenced from CMake entrypoint targets so the public libc symbol has a stable declaration.

## Risks
Signature drift between this declaration, public headers, and platform implementations would cause ABI or build failures. Type-header omissions can also break standalone target builds.

## Test/Build Signals
Build signals are successful compilation of the matching `readlinkat` entrypoint and header self-sufficiency through the listed includes.
