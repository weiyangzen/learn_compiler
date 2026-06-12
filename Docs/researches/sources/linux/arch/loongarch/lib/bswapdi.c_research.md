# Research: sources/linux/arch/loongarch/lib/bswapdi.c

## Purpose
This file provides the 64-bit byte-swap helper `__bswapdi2`, typically used as a compiler runtime fallback on configurations that need an explicit symbol.

## Important APIs/Data Structures
The only API is `unsigned long long notrace __bswapdi2(unsigned long long u)`, exported with `EXPORT_SYMBOL`.

## Control Flow
The function is a direct wrapper around `___constant_swab64(u)` with no branches or side effects.

## Dependencies
It depends on `<uapi/linux/swab.h>` for the byte-swap primitive and on the export infrastructure for cross-object visibility.

## Integration Points
Toolchain-generated code or other kernel objects can resolve `__bswapdi2` here when the compiler emits that helper.

## Risks
There is essentially no algorithmic risk; the only meaningful risk is build/link mismatch if the symbol is expected on configurations where this file is not compiled.

## Test/Build Signals
Link success for call sites expecting `__bswapdi2` is the main signal. Functional validation is trivial byte-order reversal.
