# Research: sources/linux/arch/m68k/include/asm/sun3ints.h

## Purpose
Defines Sun-3 platform-specific MMU or hardware constants.

## Important APIs/Data Structures
- Call surface: `sun3_enable_irq`, `sun3_disable_irq`, `sun3_init_IRQ`, `sun3_enable_interrupts`, `sun3_disable_interrupts`, `sun3_intreg`
- Constants/macros: `SUN3INTS_H`, `SUN3_INT_VECS`, `SUN3_VEC_FLOPPY`, `SUN3_VEC_VMESCSI0`, `SUN3_VEC_VMESCSI1`, `SUN3_VEC_CG`

## Control Flow
The header first pulls in `linux/types.h`, `linux/interrupt.h`, `asm/intersil.h`, `asm/oplib.h`, `asm/traps.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `sun3_enable_irq`, `sun3_disable_irq`, `sun3_init_IRQ`, `sun3_enable_interrupts`, `sun3_disable_interrupts`.

## Dependencies
- Direct includes: `linux/types.h`, `linux/interrupt.h`, `asm/intersil.h`, `asm/oplib.h`, `asm/traps.h`, `asm/irq.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/oplib.h`, `sources/linux/arch/m68k/include/asm/traps.h`
- External linkage points referenced or exported here include `sun3_init_IRQ`, `sun3_enable_interrupts`, `sun3_disable_interrupts`, `sun3_intreg`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `oplib.h`, `traps.h`.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
