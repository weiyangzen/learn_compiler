# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/asm/feature-fixups.h

## Purpose
Empty compatibility shim for kernel feature-fixup include references in imported PowerPC assembly.

## Important APIs/Data Structures
The file deliberately declares no APIs or data structures; its presence is the interface, allowing `#include <asm/...>` to resolve inside the selftest include path.

## Control Flow
No executable control flow. The preprocessor opens the file and contributes no definitions.

## Dependencies
Depends only on the copyloops Makefile placing the directory on the include path.

## Integration Points
Used by imported assembly files that keep their kernel include names while being compiled as standalone userspace tests.

## Risks
If future assembly starts requiring real definitions from this header, the empty shim will cause build or semantic failures.

## Test/Build Signals
Build success of copyloop targets is the only signal; there is no standalone runtime behavior.
