# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_dl.h

## Purpose
This header declares the sanitizer-common helper for discovering the runtime's own shared-object path. It isolates a tiny libc-dependent service behind one function.

## Important APIs/Data Structures
The entire public surface is `const char *DladdrSelfFName(void);`.

## Control Flow
The header contains no runtime flow. It exists solely to publish the helper signature.

## Dependencies
There are no direct includes here; the implementation file handles platform-specific dependencies such as `<dlfcn.h>`.

## Integration Points
Any sanitizer-common code that needs to ask the runtime which DSO contains it includes this header and calls the implementation in `sanitizer_dl.cpp`.

## Risks
The declaration intentionally says nothing about platform support, so callers need to know from the implementation contract that `nullptr` is a valid result on unsupported systems or lookup failures.

## Test/Build Signals
This is declaration-only metadata. Correct linkage against `sanitizer_dl.cpp` is the relevant build signal.
