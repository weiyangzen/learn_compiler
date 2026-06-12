# Research: sources/linux/arch/sparc/include/asm/oplib.h

## Purpose
Compile-time wrapper for the SPARC PROM library interface, dispatching to the 32-bit or 64-bit firmware API surface.

## Important APIs/Data Structures
- Includes `oplib_64.h` or `oplib_32.h`.
- No local declarations of its own.

## Control Flow
Compile-time selection routes PROM consumers to the correct firmware wrapper layer.

## Dependencies
- Depends on target architecture width.

## Integration Points
PROM consumers include this single header and receive the matching implementation contract.

## Risks
Minimal locally; real semantics live in the dispatched headers.

## Test/Build Signals
Build signal is successful PROM client compilation on both SPARC variants.
