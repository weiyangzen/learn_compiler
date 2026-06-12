# Research: sources/linux/drivers/irqchip/irq-renesas-irqc.c

## Purpose
This driver supports the Renesas IRQC block, exposing up to 32 external interrupts backed by per-line parent IRQ resources and configurable detection modes.

## Important APIs/data structures
- `struct irqc_priv` stores MMIO bases, per-line IRQ state, generic chip, IRQ domain, runtime PM device, and wake counter.
- `irqc_sense[]` translates Linux trigger types to `IRQC_CONFIG()` values.
- `irqc_irq_set_type()` programs trigger detection.
- `irqc_irq_handler()` clears `DETECT_STATUS` and dispatches the child domain.

## Control flow
Probe enables runtime PM, counts optional platform IRQ resources, maps MMIO, creates a linear domain, allocates one generic chip, configures enable/disable and type callbacks, binds the domain to the PM device, and requests each parent IRQ. The parent IRQ handler checks the corresponding detect bit, clears it, and calls `generic_handle_domain_irq()`. Remove tears down the domain and disables runtime PM.

## Dependencies
The file depends on platform devices, PM runtime, generic IRQ chips, linear IRQ domains, OF matching, and standard request IRQ handling.

## Integration points
The driver matches `renesas,irqc` and registers at `postcore_initcall()`, making the domain available early for platform devices. Parent IRQ resources provide the physical interrupt path, while the child domain gives Linux hwirqs 0 through `number_of_irqs - 1`.

## Risks
The driver accepts any count from 1 to 32 parent IRQs, so board data must keep IRQ resource order aligned with hardware line order. Unsupported trigger types fail with `-EINVAL`. Wake tracking increments/decrements an atomic counter but depends on balanced `irq_set_wake()` calls.

## Test/build signals
Runtime signals include `driving N irqs`, successful request of every listed parent IRQ, correct `IRQC_CONFIG()` writes for level and edge modes, cleared detect bits on handling, and wake-path marking during suspend when any child IRQ is wake-enabled.
