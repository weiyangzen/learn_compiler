# Research: sources/linux/arch/m68k/include/asm/nubus.h

## Purpose
Defines NuBus ABI or bus declarations.

## Important APIs/Data Structures
- Call surface: `__ioremap`
- Constants/macros: `_ASM_M68K_NUBUS_H`, `nubus_readb`, `nubus_readw`, `nubus_readl`, `nubus_writeb`, `nubus_writew`, `nubus_writel`, `nubus_memset_io`, `nubus_memcpy_fromio`, `nubus_memcpy_toio`

## Control Flow
The header first pulls in `asm/raw_io.h`, `asm/kmap.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `__ioremap`.

## Dependencies
- Direct includes: `asm/raw_io.h`, `asm/kmap.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/raw_io.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `raw_io.h`.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
