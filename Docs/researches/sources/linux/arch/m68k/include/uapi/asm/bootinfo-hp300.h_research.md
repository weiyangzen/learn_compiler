# Research: sources/linux/arch/m68k/include/uapi/asm/bootinfo-hp300.h

## Purpose
Defines boot information ABI or handling.

## Important APIs/Data Structures
- Constants/macros: `_UAPI_ASM_M68K_BOOTINFO_HP300_H`, `BI_HP300_MODEL`, `BI_HP300_UART_SCODE`, `BI_HP300_UART_ADDR`, `HP_320`, `HP_330`, `HP_340`, `HP_345`, `HP_350`, `HP_360`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This file integrates with the userspace ABI: libc, tooling, and kernel/userspace interfaces consume these constants or structs directly.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
