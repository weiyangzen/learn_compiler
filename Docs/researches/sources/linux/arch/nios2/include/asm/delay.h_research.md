# Research: sources/linux/arch/nios2/include/asm/delay.h

## Purpose
Defines the architecture contract for `sources/linux/arch/nios2/include/asm/delay.h` through macros, inline helpers, declarations, or data-structure layouts that other code must match exactly.

## Important APIs/Data Structures
- macro `_ASM_NIOS2_DELAY_H`
- extern `void __bad_udelay(void)`
- extern `void __bad_ndelay(void)`
- extern `unsigned long loops_per_jiffy`

## Control Flow
- This header contributes compile-time control flow by defining constants, declarations, or assembler interfaces that other translation units expand or include.

## Dependencies
- Included headers: `asm-generic/delay.h`.
- Externally supplied symbols referenced directly here include `void __bad_udelay(void)`, `void __bad_ndelay(void)`, `unsigned long loops_per_jiffy`.

## Integration Points
- Included by other translation units, so any macro, inline helper, or structure layout change propagates into every consumer at compile time.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Header changes can create broad ABI or code-generation fallout because consumers inline the resulting definitions rather than calling through a stable boundary.

## Test/Build Signals
- The header contributes no standalone tests; build success and downstream runtime behavior are the practical validation signals.
