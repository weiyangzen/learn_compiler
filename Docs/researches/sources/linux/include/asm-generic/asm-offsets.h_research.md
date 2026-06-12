# Research: sources/linux/include/asm-generic/asm-offsets.h

## Purpose
Forwards generic asm-offset consumers to the generated `asm-offsets.h` header produced by the kernel build.

## Important APIs/Data Structures
The only content is `#include <generated/asm-offsets.h>`, which provides architecture/build-generated constants for assembly code.

## Control Flow
There is no runtime flow. Include resolution happens during compilation after the generated header exists.

## Dependencies
Depends on the kernel build step that creates `generated/asm-offsets.h` before consumers include this file.

## Integration Points
Used by architecture and low-level assembly/C boundary code needing offsets into C structures.

## Risks
Including this before generated headers are available causes build failure. Stale generated offsets can break assembly code at runtime.

## Test/Build Signals
The signal is successful full kernel build ordering: generated offsets exist before assembly or low-level C files include this forwarding header.
