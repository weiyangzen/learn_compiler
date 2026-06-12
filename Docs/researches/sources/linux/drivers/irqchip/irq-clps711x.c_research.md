# Research: sources/linux/drivers/irqchip/irq-clps711x.c

## Purpose
This file implements the Cirrus CLPS711X/EP7209 interrupt controller. It maps a fixed table of enabled, FIQ, and EOI-capable interrupt lines into a legacy IRQ domain and installs a root IRQ handler.

## Important APIs/Data Structures
`clps711x_irqs[]` records per-hwirq flags and optional EOI register offsets. The global `clps711x_intc` state stores base, mask/status register pointers, domain, and domain ops. `clps711x_intc_chip` supplies EOI, mask, and unmask callbacks.

## Control Flow
Initialization maps the SoC register block, initializes status/mask register pointers, masks all interrupt banks, allocates legacy descriptors, creates a legacy domain, sets it as default, and installs `clps711x_irqh()`. The handler repeatedly checks enabled pending bits in bank 0 and bank 1 and dispatches the highest-numbered pending bit.

## Dependencies
It depends on OF address translation, legacy IRQ domains/descriptors, ARM exception handling, and optional FIQ initialization under `CONFIG_FIQ`.

## Integration Points
It binds `cirrus,ep7209-intc`. Lines marked FIQ are mapped to `handle_bad_irq` with `IRQ_NOAUTOEN`, while EOI-capable regular lines use `handle_fasteoi_irq`.

## Risks
Only the first two 16-bit banks are dispatched by the handler even though bank 3 registers are initialized. Invalid or unset entries in `clps711x_irqs[]` map to no handler. FIQ lines are deliberately not handled as normal IRQs.

## Test/Build Signals
Runtime signals include successful legacy domain creation, default domain assignment, masked startup state, correct EOI writes for timer/RTC/UART-style lines, and optional FIQ setup when configured.
