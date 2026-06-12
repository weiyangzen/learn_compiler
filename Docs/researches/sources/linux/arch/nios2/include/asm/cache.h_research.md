# Research: sources/linux/arch/nios2/include/asm/cache.h

## Purpose
Defines the architecture contract for `sources/linux/arch/nios2/include/asm/cache.h` through macros, inline helpers, declarations, or data-structure layouts that other code must match exactly.

## Important APIs/Data Structures
- macro `_ASM_NIOS2_CACHE_H`
- macro `NIOS2_DCACHE_SIZE`
- macro `NIOS2_ICACHE_SIZE`
- macro `NIOS2_DCACHE_LINE_SIZE`
- macro `NIOS2_ICACHE_LINE_SHIFT`
- macro `NIOS2_ICACHE_LINE_SIZE`
- macro `L1_CACHE_SHIFT`
- macro `L1_CACHE_BYTES`

## Control Flow
- This header contributes compile-time control flow by defining constants, declarations, or assembler interfaces that other translation units expand or include.

## Dependencies
- Dependencies are mostly implicit in the source form and build placement of this file.

## Integration Points
- Included by other translation units, so any macro, inline helper, or structure layout change propagates into every consumer at compile time.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Header changes can create broad ABI or code-generation fallout because consumers inline the resulting definitions rather than calling through a stable boundary.

## Test/Build Signals
- The header contributes no standalone tests; build success and downstream runtime behavior are the practical validation signals.
