# Research: sources/linux/arch/arm/mach-orion5x/irq.c

## Purpose
Legacy interrupt-controller integration for Orion5x. It wires the bridge IRQ cause/mask registers into the ARM exception path and instantiates GPIO IRQ banks 0-31.

## Important APIs/Data Structures
Notable callable symbols: `orion5x_legacy_handle_irq`, `readl_relaxed`, `__fls`, `handle_IRQ`, `orion5x_init_irq`, `orion_irq_init`, `set_handle_irq`.
Notable structs/types: `pt_regs`.

## Control Flow
`orion5x_init_irq()` initializes the shared Orion IRQ controller, installs `orion5x_legacy_handle_irq()` as the ARM exception handler, and then registers GPIO IRQ cascades. At runtime the handler reads bridge cause/mask registers, picks the highest pending bit, and forwards it to `handle_IRQ()`.

## Dependencies
Direct include dependencies: `linux/gpio.h`, `linux/kernel.h`, `linux/irq.h`, `linux/io.h`, `plat/orion-gpio.h`, `plat/irq.h`, `asm/exception.h`, `bridge-regs.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `orion5x_init`.

## Risks
Touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
