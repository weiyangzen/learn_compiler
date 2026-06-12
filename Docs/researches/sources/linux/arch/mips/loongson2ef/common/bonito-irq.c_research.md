# Research: sources/linux/arch/mips/loongson2ef/common/bonito-irq.c

## Purpose
- Provides the IRQ chip implementation for Bonito/Loongson board interrupts.

## Important APIs/Data Structures
- `bonito_irq_enable()` and `bonito_irq_disable()` manipulate `LOONGSON_INTENSET` and `LOONGSON_INTENCLR`.
- `bonito_irq_init()` installs the chip and level handler for the 32-board IRQ range and optionally reserves the DMA-timeout IRQ on Loongson 2E.

## Control Flow
- Initialization iterates through the Bonito IRQ range and binds each IRQ to `bonito_irq_type` with `handle_level_irq`.
- On 2E systems it separately requests the DMA timeout IRQ with `no_action` so the line is owned and visible.

## Dependencies
- Depends on `loongson.h` register definitions and generic IRQ core helpers.

## Integration Points
- Forms the board-interrupt layer on top of the generic MIPS CPU IRQ logic for Loongson systems.

## Risks
- Interrupt-mask mistakes here break all board-level IRQ delivery for the Bonito bridge.

## Test/Build Signals
- Correct delivery of board IRQs and absence of the DMA-timeout request error are the runtime signals.
