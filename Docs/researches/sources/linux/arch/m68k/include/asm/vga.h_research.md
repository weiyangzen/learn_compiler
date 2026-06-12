# Research: sources/linux/arch/m68k/include/asm/vga.h

## Purpose
Defines VGA I/O shim definitions.

## Important APIs/Data Structures
- Constants/macros: `_ASM_M68K_VGA_H`, `inb_p`, `inw_p`, `outb_p`, `outw`, `readb`, `writeb`, `writew`

## Control Flow
The header first pulls in `asm/io.h`, `asm/kmap.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `asm/io.h`, `asm/kmap.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
