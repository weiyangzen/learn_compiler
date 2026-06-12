# Research: sources/linux/drivers/mfd/max8998-irq.c

## Purpose
This file implements nested interrupt support for the Maxim MAX8998 and LP3974 MFD family. It maps four interrupt status registers into Linux IRQ domain entries and manages hardware mask registers.

## Important APIs and Data Structures
`struct max8998_irq_data` maps logical IRQs to a 1-based hardware status register index and bit mask. `max8998_irqs[]` enumerates DC input, JIG, power, alarm, charger, and low-battery events. `max8998_irq_chip` provides bus locking plus mask/unmask hooks. Public lifecycle APIs are `max8998_irq_init()`, `max8998_irq_resume()`, and `max8998_irq_exit()`.

## Control Flow
`max8998_irq_init()` exits early if no parent IRQ is supplied, initializes `irqlock`, masks all individual interrupt registers, masks status registers, creates an IRQ domain using `max8998->irq_base`, requests the main threaded IRQ, and optionally requests the ONO IRQ. `max8998_irq_thread()` bulk-reads interrupt status registers, applies current masks, finds each mapped Linux IRQ, and calls `handle_nested_irq()`. If a mapping is unexpectedly missing, it disables the parent IRQ and returns `IRQ_NONE`. Resume manually invokes the threaded handler to clear latched events.

## Dependencies
The implementation depends on `linux/mfd/max8998-private.h`, IRQ domain APIs, and register helpers exported by `max8998.c`.

## Integration Points
`max8998.c` calls `max8998_irq_init()` during probe and `max8998_irq_exit()` on probe failure. Child devices consume nested IRQs through the IRQ domain and resources defined in MAX8998 headers.

## Risks
`max8998_irq_domain_map()` declares `struct max8997_dev *max8998 = d->host_data;`, which appears type-inconsistent with the rest of the file and relies on compatible leading fields or a compile-visible typedef accident. The handler disables the parent IRQ on a missing mapping, which can permanently stop interrupt service. Optional ONO IRQ failures are logged but do not fail initialization. Non-devm `request_threaded_irq()` is mixed with manual cleanup.

## Test and Build Signals
Build with `CONFIG_MFD_MAX8998` and IRQ domain support. Runtime validation should cover parent IRQ demux, RTC alarm events, charger events, ONO wake behavior, and LP3974 resume read-and-clear behavior.
