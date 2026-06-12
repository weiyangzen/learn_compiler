# Research: sources/linux/drivers/gpio/gpio-stmpe.c

## Purpose
`gpio-stmpe.c` exposes GPIO blocks on ST-Ericsson STMPE MFD devices. It supports up to 24 GPIOs, variant-specific register layouts, GPIO alternate-function requests, optional nested interrupts, and debugfs display of direction, value, and IRQ settings.

## Important APIs/data structures
`struct stmpe_gpio` stores the gpiochip, parent `struct stmpe`, IRQ mutex, no-request mask, and cached interrupt-control registers for rising edge, falling edge, and interrupt enable. `template_chip` defines sleepable GPIO callbacks. `stmpe_gpio_irq_chip` uses bus lock/sync-unlock to batch register writes.

## Control flow
Probe gets the parent STMPE MFD data, validates GPIO count, allocates state, copies the template gpiochip, reads optional `st,norequest-mask`, enables the STMPE GPIO block, optionally requests the parent threaded IRQ, configures nested gpio IRQ support, and registers the chip. GPIO request rejects masked lines and selects GPIO alternate function through `stmpe_set_altfunc()`. Get/set/direction operations read or write STMPE registers, handling variants that share set/clear registers. IRQ type updates cached rising/falling registers except on variants without those registers. Bus sync unlock writes only changed cached registers, with STMPE1600-specific read priming. The threaded parent IRQ reads status banks, filters by cached IE bits, handles nested child IRQs, and clears status/edge-detect registers on variants that require it.

## Dependencies
The driver depends on the STMPE MFD core, platform devices, gpiolib, threaded IRQs, cleanup helpers, string choice helpers, optional debugfs, and variant register indexes from `linux/mfd/stmpe.h`.

## Integration points
The platform driver name is `stmpe-gpio` and OF compatible is `st,stmpe-gpio`. It is registered at `subsys_initcall()` time. The driver integrates with the MFD parent's block enable/disable lifecycle and uses the parent's IRQ as a threaded nested interrupt source when supplied.

## Risks
Variant differences are substantial: some parts lack rising/falling registers, some clear status on read, and STMPE1600 has different status register ordering and requires read priming. `norequest_mask` prevents line requests and IRQ mappings for unavailable lines, but incorrect firmware masks can expose invalid lines. Cached IRQ registers must stay synchronized through bus lock/unlock. All GPIO operations can sleep because they use the MFD bus.

## Test/build signals
Build coverage requires STMPE MFD support and optional debugfs paths. Runtime tests should cover each supported STMPE variant, GPIO request alternate-function selection, no-request mask rejection and IRQ valid-mask clearing, set/clear shared-register behavior, direction get/set, threaded IRQ handling, rising/falling type setup, status clearing differences, block disable cleanup, and debugfs output when enabled.
