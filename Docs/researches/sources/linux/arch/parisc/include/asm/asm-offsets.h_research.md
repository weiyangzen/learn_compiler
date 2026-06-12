# Research: sources/linux/arch/parisc/include/asm/asm-offsets.h

## Purpose
Indirection header that exposes generated assembly offsets to PARISC assembly sources.

## Important APIs/Data Structures
The file is intentionally thin and mostly acts as a forwarding shim or manifest rather than owning a large API surface.

## Control Flow
No local logic; it simply includes `generated/asm-offsets.h` so assembly code can rely on build-generated structure offsets.

## Dependencies
Direct include dependencies: `generated/asm-offsets.h`. The file also depends on generated build artifacts.

## Integration Points
Used by assembly files such as the boot entry code and low-level exception paths.

## Risks
Build ordering matters: if the generated header is stale or missing, assembly code compiles against wrong offsets or fails outright.

## Test/Build Signals
Signal is that offset-generation runs before assembly compilation and assembly users include this header successfully.
