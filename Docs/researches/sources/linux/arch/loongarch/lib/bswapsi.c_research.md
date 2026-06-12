# Research: sources/linux/arch/loongarch/lib/bswapsi.c

## Purpose
This file provides the 32-bit byte-swap helper `__bswapsi2` for compiler/runtime consumers.

## Important APIs/Data Structures
The only API is `unsigned int notrace __bswapsi2(unsigned int u)`, exported with `EXPORT_SYMBOL`.

## Control Flow
The function immediately returns `___constant_swab32(u)` without any extra logic.

## Dependencies
It depends on the swab helper definitions and symbol-export machinery.

## Integration Points
This symbol is typically used to satisfy compiler-emitted helper references on configurations that need it.

## Risks
The implementation is straightforward; the main risk is configuration/build mismatch causing unresolved helper references.

## Test/Build Signals
Successful linkage for callers of `__bswapsi2` is the main signal, with trivial functional byte-order validation.
