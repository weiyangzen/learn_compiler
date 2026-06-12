# Research: sources/linux/arch/mips/loongson2ef/lemote-2f/irq.c

## Purpose
- Implements the Lemote 2F family interrupt routing, including a custom i8259 IRQ probe that avoids the generic hang-prone path.

## Important APIs/Data Structures
- `mach_i8259_irq()` reads the PIC ISR directly under `i8259A_lock`, handles the cascade line, and filters spurious IRQ7.
- `mach_irq_dispatch()` routes timer, north-bridge, CPU UART, and south-bridge interrupt classes to the correct handlers.
- `mach_init_irq()` configures southbridge polarity/edge, initializes CPU, PIC, and Bonito IRQ support, and requests cascade handlers.

## Control Flow
- IRQ delivery first classifies CP0 pending bits, then for southbridge interrupts walks PIC state manually instead of using `i8259_irq()`.

## Dependencies
- Builds on common Loongson IRQ setup, PIC registers, Bonito helpers, and machine constants from `loongson.h`.

## Integration Points
- The custom `mach_i8259_irq()` is also consumed by the Lemote suspend code to identify valid wakeup sources.

## Risks
- Manual PIC probing is board-specific and tightly coupled to interrupt polarity assumptions; mistakes can cause missed or repeated interrupts.

## Test/Build Signals
- Correct operation requires stable timer, keyboard, SCI, UART, and PCI/Bonito interrupt delivery, especially during suspend wake testing.
