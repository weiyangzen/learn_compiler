# Research: sources/linux/arch/m68k/include/asm/virtconvert.h

## Purpose
Defines virtual platform or address translation helpers.

## Important APIs/Data Structures
- Call surface: `__pa`, `__va`
- Constants/macros: `__VIRT_CONVERT__`, `virt_to_phys`, `phys_to_virt`, `virt_to_bus`

## Control Flow
The header first pulls in `linux/compiler.h`, `linux/mmzone.h`, `asm/setup.h`, `asm/page.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `__pa`, `__va`.

## Dependencies
- Direct includes: `linux/compiler.h`, `linux/mmzone.h`, `asm/setup.h`, `asm/page.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/setup.h`, `sources/linux/arch/m68k/include/uapi/asm/setup.h`, `sources/linux/arch/m68k/include/asm/page.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `setup.h`, `setup.h`, `page.h`.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
