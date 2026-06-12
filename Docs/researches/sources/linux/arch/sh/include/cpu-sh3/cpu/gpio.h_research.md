# Research: sources/linux/arch/sh/include/cpu-sh3/cpu/gpio.h

## Purpose
Defines SH3 GPIO register offsets, data-direction bits, and helper constants.

## Important APIs/Data Structures
- Important macros and constants include `_CPU_SH3_GPIO_H`, `PORT_PACR`, `PORT_PBCR`, `PORT_PCCR`, `PORT_PDCR`, `PORT_PECR`, `PORT_PFCR`, `PORT_PGCR`, ....

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Most behavior is declarative; runtime code elsewhere interprets these register offsets, bit definitions, or IDs when programming the hardware block.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_SUBTYPE_SH7709`, `CONFIG_CPU_SUBTYPE_SH7720`, `CONFIG_CPU_SUBTYPE_SH7721`.
- CPU-family headers in this subtree are typically consumed through higher-level `asm/` selector headers, so they depend on the active SH CPU family chosen at build time.

## Integration Points
- This CPU-specific header feeds the SH architecture selector headers, board support code, or drivers for the matching SoC family.
- The definitions here are typically consumed by architecture setup code or platform drivers that program the named hardware block.

## Risks
- Register-definition errors are difficult to validate without the exact target hardware and often fail as hangs or nonresponsive peripherals.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `_CPU_SH3_GPIO_H`, `PORT_PACR`, `PORT_PBCR`, `PORT_PCCR`, `PORT_PDCR`, `PORT_PECR`, ... without falling back to generic definitions.
- File shape signal: this header is 78 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
