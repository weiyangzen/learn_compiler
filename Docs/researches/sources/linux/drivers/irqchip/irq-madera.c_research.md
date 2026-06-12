# Research: sources/linux/drivers/irqchip/irq-madera.c

## Purpose
This platform driver provides interrupt support for Cirrus Logic Madera codecs. It maps codec interrupt status/mask registers into a regmap IRQ chip and coordinates host IRQ polarity and suspend/resume behavior with the parent MFD device.

## Important APIs/Data Structures
`madera_irqs[]` maps each `MADERA_IRQ_*` logical IRQ to a status register offset and mask bit. `madera_irq_chip` is a `struct regmap_irq_chip` describing status, mask, ack bases, runtime PM use, and all mapped IRQs. PM callbacks temporarily disable and re-enable the host IRQ around system sleep phases.

## Control Flow
`madera_irq_probe()` obtains parent MFD state, determines host IRQ flags from platform data or the IRQ descriptor, rejects edge-triggered host interrupts, optionally flips codec polarity for active-high hosts, then calls `regmap_add_irq_chip()`. It stores the IRQ device pointer in the parent MFD state for sibling drivers. Remove clears that pointer and deletes the regmap IRQ chip. Sleep callbacks disable the IRQ before normal suspend, re-enable it for noirq wake handling, then reverse that sequencing on resume.

## Dependencies
It depends on regmap IRQ support, the Madera MFD core and register definitions, runtime PM-aware regmap access, Linux platform driver registration, and host IRQ descriptor trigger metadata.

## Integration Points
The platform driver name is `"madera-irq"` and has a soft dependency on the Madera core. Child MFD devices consume IRQs exposed by the regmap IRQ domain stored in `madera->irq_data`.

## Risks
Host interrupts must be level-triggered; edge flags fail probe. If firmware leaves trigger type unspecified, the driver assumes active low. Suspend sequencing is delicate because runtime PM is unavailable during parts of system sleep.

## Test/Build Signals
Signals include regmap IRQ chip registration, correct polarity update for active-high hosts, child IRQ consumers resolving codec IRQs, and suspend/resume wake interrupts being serviced without runtime PM access failures.
