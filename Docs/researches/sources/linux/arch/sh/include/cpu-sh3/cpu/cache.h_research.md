# Research: sources/linux/arch/sh/include/cpu-sh3/cpu/cache.h

## Purpose
Provides CPU-family cache geometry, register definitions, or cache-op constants used by SH cache initialization and maintenance code.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_CPU_SH3_CACHE_H`, `L1_CACHE_SHIFT`, `SH_CACHE_VALID`, `SH_CACHE_UPDATED`, `SH_CACHE_COMBINED`, `SH_CACHE_ASSOC`, `SH_CCR`, `CCR_CACHE_CE`, ....

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Most behavior is declarative; runtime code elsewhere interprets these register offsets, bit definitions, or IDs when programming the hardware block.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_SUBTYPE_SH7705`, `CONFIG_CPU_SUBTYPE_SH7710`, `CONFIG_CPU_SUBTYPE_SH7720`, `CONFIG_CPU_SUBTYPE_SH7721`.
- CPU-family headers in this subtree are typically consumed through higher-level `asm/` selector headers, so they depend on the active SH CPU family chosen at build time.

## Integration Points
- This CPU-specific header feeds the SH architecture selector headers, board support code, or drivers for the matching SoC family.
- The definitions here are typically consumed by architecture setup code or platform drivers that program the named hardware block.

## Risks
- Register-definition errors are difficult to validate without the exact target hardware and often fail as hangs or nonresponsive peripherals.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_CPU_SH3_CACHE_H`, `L1_CACHE_SHIFT`, `SH_CACHE_VALID`, `SH_CACHE_UPDATED`, `SH_CACHE_COMBINED`, `SH_CACHE_ASSOC`, ... without falling back to generic definitions.
- File shape signal: this header is 40 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
