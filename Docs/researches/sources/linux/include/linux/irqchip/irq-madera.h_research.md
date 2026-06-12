# Research: sources/linux/include/linux/irqchip/irq-madera.h

## Purpose
This header defines interrupt IDs and child-driver convenience wrappers for Cirrus Logic Madera MFD audio codecs.

## Important APIs and Data Structures
It enumerates 72 `MADERA_IRQ_*` sources covering clock/FLL locks, headset/mic detection, jack detect edges, DRC/ASRC locks, DSP IRQs, headphone/speaker faults, GPIOs, and DSP bus errors. Helpers are `madera_get_irq_mapping()`, `madera_request_irq()`, `madera_free_irq()`, and `madera_set_irq_wake()`.

## Control Flow
MFD child drivers translate a Madera-local IRQ ID to a Linux virq with `regmap_irq_get_virq()`, then request a oneshot threaded interrupt, free it, or set wake capability through wrappers.

## Dependencies
The header depends on generic interrupt APIs and `linux/mfd/madera/core.h`, including `struct madera`, `irq_dev`, and `irq_data`.

## Integration Points
It integrates Madera child drivers with the parent regmap IRQ controller and generic threaded IRQ APIs.

## Risks
If `madera->irq_dev` is absent, wrappers return or ignore `-ENODEV`. Child drivers must use correct local IRQ IDs; mismatches attach handlers to unrelated codec events.

## Test/Build Signals
Tests should cover each wrapper with and without IRQ device registration, local-to-virq mapping, threaded handler execution, wake enable/disable, and representative codec event interrupts.
