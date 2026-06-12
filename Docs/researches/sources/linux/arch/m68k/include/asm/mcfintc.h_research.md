# Research: sources/linux/arch/m68k/include/asm/mcfintc.h

## Purpose
Defines interrupt controller definitions.

## Important APIs/Data Structures
- Call surface: `mcf_autovector`, `mcf_setimr`, `mcf_clrimr`
- Constants/macros: `mcfintc_h`, `MCFSIM_ICR_AUTOVEC`, `MCFSIM_ICR_LEVEL0`, `MCFSIM_ICR_LEVEL1`, `MCFSIM_ICR_LEVEL2`, `MCFSIM_ICR_LEVEL3`, `MCFSIM_ICR_LEVEL4`, `MCFSIM_ICR_LEVEL5`, `MCFSIM_ICR_LEVEL6`, `MCFSIM_ICR_LEVEL7`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `mcf_autovector`, `mcf_setimr`, `mcf_clrimr`.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
