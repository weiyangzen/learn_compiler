# Research: sources/linux/arch/m68k/include/uapi/asm/bootinfo-amiga.h

## Purpose
Defines boot information ABI or handling.

## Important APIs/Data Structures
- Constants/macros: `_UAPI_ASM_M68K_BOOTINFO_AMIGA_H`, `BI_AMIGA_MODEL`, `BI_AMIGA_AUTOCON`, `BI_AMIGA_CHIP_SIZE`, `BI_AMIGA_VBLANK`, `BI_AMIGA_PSFREQ`, `BI_AMIGA_ECLOCK`, `BI_AMIGA_CHIPSET`, `BI_AMIGA_SERPER`, `AMI_UNKNOWN`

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
