# Research: sources/linux/drivers/irqchip/irq-renesas-intc-irqpin.c

## Purpose
This platform driver handles older Renesas INTC external IRQ pin blocks. It manages up to eight external interrupt pins with configurable sense, priority masking, optional shared parent IRQs, and wake tracking.

## Important APIs/data structures
- `struct intc_irqpin_priv` stores register banks, IRQ metadata, chip instance, domain, wake count, and probe configuration.
- `struct intc_irqpin_iomem` abstracts 8-bit versus 32-bit register access.
- `intc_irqpin_irq_set_type()` maps Linux trigger types into hardware sense fields.
- `intc_irqpin_irq_handler()` and `intc_irqpin_shared_irq_handler()` demultiplex dedicated or shared parent IRQs.

## Control flow
Probe reads DT properties such as `sense-bitfield-width` and `control-parent`, maps mandatory and optional register banks, detects the number of parent IRQ resources, optionally switches IRLM mode, masks priorities, clears pending sources, detects whether all pins share one parent IRQ, chooses enable/disable callbacks, creates a simple domain, requests parent IRQs, then unmasks priority levels. IRQ handlers check source bits, clear or mask as needed, and call `generic_handle_domain_irq()`.

## Dependencies
The driver depends on platform resources, PM runtime, simple IRQ domains, raw spinlocks for slow read-modify-write paths, Renesas OF match data, and generic interrupt request APIs.

## Integration points
Compatible strings cover `renesas,intc-irqpin`, `renesas,intc-irqpin-r8a7778`, `renesas,intc-irqpin-r8a7779`, and `renesas,irqpin-rmobile`. The domain is tied to the platform device for PM and exposes hwirqs for child devices.

## Risks
Register resource sizes determine access width, so DT resource mistakes can silently select impossible layouts or fail probe. Shared IRQ mode requires careful source scanning to avoid losing events. Wake state is tracked atomically and only surfaced during suspend through `device_set_wakeup_path()`.

## Test/build signals
Build coverage needs platform IRQ and PM runtime support. Runtime signals are a `driving N irqs` log, correct behavior with dedicated and shared parent IRQs, trigger type programming for all supported senses, and suspend wake-path marking when wake is enabled.
