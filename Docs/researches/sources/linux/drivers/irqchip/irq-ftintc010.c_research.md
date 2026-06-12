# Research: sources/linux/drivers/irqchip/irq-ftintc010.c

## Purpose
`irq-ftintc010.c` implements the Faraday FTINTC010 interrupt controller and compatible Gemini/Moxart variants. It provides a simple 32-line root controller with programmable trigger mode and polarity.

## Important APIs/Data Structures
- `struct ft010_irq_data` stores MMIO base, chip, and domain.
- Static `firq` provides the singleton IRQ entry context.
- `ft010_irq_chip` supplies ack, mask, unmask, and set-type callbacks.
- `ft010_irqchip_handle_irq()` loops over IRQ status bits.

## Control Flow
OF init disables buggy idle polling, maps registers, masks IRQ and FIQ sources, creates a simple 32-line domain, and installs the root handler. Mapping assigns the chip with `handle_bad_irq` until the child sets a supported type. `ft010_irq_set_type()` switches the flow handler and programs mode/polarity bits for level-low, level-high, edge-falling, or edge-rising.

## Dependencies
The driver depends on ARM IRQ entry, OF address parsing, irq domains, MMIO, CPU idle polling control, and fixed Faraday register layout.

## Integration Points
Compatible strings `faraday,ftintc010`, `cortina,gemini-interrupt-controller`, and `moxa,moxart-ic` share this implementation.

## Risks
`WARN(!f->base, ...)` does not abort if mapping fails, so a missing mapping can lead to bad MMIO access. Lines remain bad until a trigger type is configured. FIQ registers are only masked, not otherwise supported.

## Test/Build Signals
Runtime signals include successful domain creation, no null-base warning, working trigger changes, and interrupts clearing through `FT010_IRQ_CLEAR`.
