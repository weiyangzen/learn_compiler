# Research: sources/linux/drivers/gpio/gpio-eic-sprd.c

## Purpose
Spreadtrum external interrupt controller GPIO driver. It exposes input-only EIC lines for debounce, latch, async, and sync EIC submodules, all sharing a single parent interrupt line.

## Important APIs and Data Structures
`enum sprd_eic_type` distinguishes four hardware variants. `struct sprd_eic` stores a gpiochip, notifier block, up to three bank bases, type, lock, and parent IRQ. Variant match data maps compatibles to EIC types. Register definitions are type-specific.

## Control Flow
Probe gets variant data and parent IRQ, maps one to three bank resources, initializes type-specific gpiochip callbacks, sets up a gpio irqchip, registers the chip, and registers an atomic notifier. The parent chained handler calls an atomic notifier chain so every registered EIC subtype checks its own masked status registers. `sprd_eic_handle_one_type()` walks banks and dispatches mapped child IRQs. Debounce and latch variants emulate edge triggers by toggling level polarity after handling.

## Dependencies
Depends on platform MMIO resources, OF match data, GPIO core, irqchip support, spinlocks, and atomic notifier chains.

## Integration Points
Compatibles are `sprd,sc9860-eic-debounce`, `sprd,sc9860-eic-latch`, `sprd,sc9860-eic-async`, and `sprd,sc9860-eic-sync`. All instances share `sprd_eic_irq_notifier`, reflecting shared hardware IRQ wiring.

## Risks
EICs are input-only; set is a no-op for debounce. Latch has no get callback. Debounce request/free manipulates data mask bits. Edge emulation for debounce/latch can race with level changes and retries with a warning. Debounce argument is divided by 1000, converting microseconds to milliseconds.

## Test and Build Signals
Build requires notifier, GPIO, and IRQ support. Runtime tests should cover all four compatibles, one to three banks, shared-parent IRQ demux, debounce config, supported trigger modes by type, and notifier unregister cleanup.
