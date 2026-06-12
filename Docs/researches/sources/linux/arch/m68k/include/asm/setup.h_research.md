# Research: sources/linux/arch/m68k/include/asm/setup.h

## Purpose
Declares platform setup state or boot configuration.

## Important APIs/Data Structures
- Types: `struct m68k_mem_info`
- Call surface: `m68k_machtype`, `m68k_cputype`, `m68k_fputype`, `m68k_mmutype`, `vme_brdtype`, `m68k_is040or060`, `m68k_num_memory`, `m68k_realnum_memory`
- Constants/macros: `_M68K_SETUP_H`, `CL_SIZE`, `MACH_IS_AMIGA`, `MACH_AMIGA_ONLY`, `MACH_TYPE`, `MACH_IS_ATARI`, `MACH_ATARI_ONLY`, `MACH_IS_MAC`, `MACH_MAC_ONLY`, `MACH_IS_SUN3`

## Control Flow
The header first pulls in `uapi/asm/bootinfo.h`, `uapi/asm/setup.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `uapi/asm/bootinfo.h`, `uapi/asm/setup.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/uapi/asm/bootinfo.h`, `sources/linux/arch/m68k/include/uapi/asm/setup.h`
- External linkage points referenced or exported here include `m68k_machtype`, `m68k_cputype`, `m68k_fputype`, `m68k_mmutype`, `vme_brdtype`, `m68k_is040or060`, `m68k_num_memory`, `m68k_realnum_memory`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `bootinfo.h`, `setup.h`.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
