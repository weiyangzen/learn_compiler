# Research: sources/linux/arch/m68k/include/asm/video.h

## Purpose
Defines framebuffer or video glue.

## Important APIs/Data Structures
- Constants/macros: `_ASM_VIDEO_H_`, `pgprot_framebuffer`

## Control Flow
The header first pulls in `asm/page.h`, `asm/setup.h`, `asm-generic/video.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `asm/page.h`, `asm/setup.h`, `asm-generic/video.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/page.h`, `sources/linux/arch/m68k/include/asm/setup.h`, `sources/linux/arch/m68k/include/uapi/asm/setup.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `page.h`, `setup.h`, `setup.h`.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
