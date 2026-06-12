# Research: sources/linux/arch/mips/include/asm/irq_gt641xx.h

## Purpose
Galileo/Marvell GT641xx IRQ definitions. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Exported entry points include `gt641xx_irq_dispatch()`, `gt641xx_irq_init()`. The macro surface is anchored by `GT641XX_IRQ_BASE`, `GT641XX_MEMORY_OUT_OF_RANGE_IRQ`, `GT641XX_DMA_OUT_OF_RANGE_IRQ`, `GT641XX_CPU_ACCESS_OUT_OF_RANGE_IRQ`, `GT641XX_DMA0_IRQ`, `GT641XX_DMA1_IRQ`, `GT641XX_DMA2_IRQ`, `GT641XX_DMA3_IRQ`, `GT641XX_TIMER0_IRQ`, `GT641XX_TIMER1_IRQ`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `gt641xx_irq_dispatch()`, `gt641xx_irq_init()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 47 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
