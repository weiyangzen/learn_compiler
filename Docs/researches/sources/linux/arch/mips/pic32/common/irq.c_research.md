# Research: sources/linux/arch/mips/pic32/common/irq.c

## Purpose
This file provides the PIC32 architecture IRQ initialization hook. It delegates interrupt-controller setup to the generic irqchip/of infrastructure.

## Important APIs/data structures
- `arch_init_irq()`: PIC32 architecture entry point for IRQ setup.
- `irqchip_init()`: generic helper invoked to discover and initialize interrupt controllers.

## Control flow
When the architecture calls `arch_init_irq()`, the function simply invokes `irqchip_init()`, which scans registered IRQ controller descriptions and initializes them.

## Dependencies
- Linux irqchip infrastructure.
- MIPS architecture expectation that the platform implements `arch_init_irq()`.

## Integration points
- This is the PIC32-side hook that bridges generic early boot into the IRQ controller drivers described elsewhere, typically via device tree.

## Risks
- The simplicity means all behavior is outsourced; if IRQ controller descriptions are missing or wrong, there is no PIC32-specific fallback.

## Test/build signals
- Successful interrupt-controller bring-up depends on `irqchip_init()` finding matching irqchip descriptions.
- Build validation is straightforward because the file only contributes one required architecture symbol.
