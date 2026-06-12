# Research: sources/linux/arch/nios2/include/asm/cpuinfo.h

## Purpose
Defines the architecture contract for `sources/linux/arch/nios2/include/asm/cpuinfo.h` through macros, inline helpers, declarations, or data-structure layouts that other code must match exactly.

## Important APIs/Data Structures
- struct cpuinfo
- macro `_ASM_NIOS2_CPUINFO_H`
- extern `struct cpuinfo cpuinfo`
- extern `void setup_cpuinfo(void)`

## Control Flow
- This header contributes compile-time control flow by defining constants, declarations, or assembler interfaces that other translation units expand or include.

## Dependencies
- Included headers: `linux/types.h`.
- Externally supplied symbols referenced directly here include `struct cpuinfo cpuinfo`, `void setup_cpuinfo(void)`.

## Integration Points
- Included by other translation units, so any macro, inline helper, or structure layout change propagates into every consumer at compile time.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Header changes can create broad ABI or code-generation fallout because consumers inline the resulting definitions rather than calling through a stable boundary.

## Test/Build Signals
- The header contributes no standalone tests; build success and downstream runtime behavior are the practical validation signals.
