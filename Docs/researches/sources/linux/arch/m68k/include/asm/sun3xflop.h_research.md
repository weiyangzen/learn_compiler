# Research: sources/linux/arch/m68k/include/asm/sun3xflop.h

## Purpose
Declares Sun-3 platform-specific MMU or hardware constants.

## Important APIs/Data Structures
- Types: `struct sun3xflop_private`
- Call surface: `pr_crit`, `panic`, `floppy_interrupt`, `floppy_set_flags`, `udelay`
- Constants/macros: `__ASM_SUN3X_FLOPPY_H`, `SUN3X_FDC_IRQ`, `FCR_TC`, `FCR_EJECT`, `FCR_MTRON`, `FCR_DSEL1`, `FCR_DSEL0`, `release_region`, `request_region`, `NO_FLOPPY_ASSEMBLER`

## Control Flow
The header first pulls in `linux/pgtable.h`, `asm/page.h`, `asm/irq.h`, `asm/sun3x.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `pr_crit`, `panic`, `floppy_interrupt`, `floppy_set_flags`, `udelay`.

## Dependencies
- Direct includes: `linux/pgtable.h`, `asm/page.h`, `asm/irq.h`, `asm/sun3x.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/pgtable.h`, `sources/linux/arch/m68k/include/asm/page.h`, `sources/linux/arch/m68k/include/asm/sun3x.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `pgtable.h`, `page.h`, `sun3x.h`.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
