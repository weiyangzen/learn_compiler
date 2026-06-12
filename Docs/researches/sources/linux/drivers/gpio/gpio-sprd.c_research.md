# Research: sources/linux/drivers/gpio/gpio-sprd.c

## Purpose
`gpio-sprd.c` implements Spreadtrum SC9860-style GPIO support for 256 GPIOs arranged as 16 banks of 16 lines. It provides GPIO direction/data operations and chained parent IRQ handling.

## Important APIs/data structures
`struct sprd_gpio` stores the gpiochip, MMIO base, raw spinlock, and parent IRQ. Helpers calculate per-bank base addresses and per-bank bit positions. `sprd_gpio_irqchip` provides ack, mask, unmask, and type callbacks.

## Control flow
Probe gets the parent IRQ, maps MMIO, initializes the spinlock, fills the 256-line gpiochip callbacks, configures a single-parent chained gpio IRQ chip, and registers the chip. Request/free set or clear the data mask register for a line. Direction input clears DIR and enables input; direction output sets DIR, disables input, and writes DATA. IRQ type writes IS, IBE, IEV, and IC registers according to edge or level type and selects the appropriate flow handler. The parent handler iterates all banks, reads masked interrupt status, and dispatches every pending bit through the gpio IRQ domain.

## Dependencies
The driver depends on platform resources, OF matching, gpiolib, gpiolib IRQ helpers, raw spinlocks, and chained IRQ handling.

## Integration points
The OF compatible is `sprd,sc9860-gpio`. The driver exposes one dynamic gpiochip with 256 lines and a child IRQ domain under one parent IRQ.

## Risks
The bank size and line count are fixed in the driver; variants with fewer lines need valid firmware constraints elsewhere or would expose too many lines. `sprd_gpio_get()` reads the DATA register, not a separate input-value register, so correctness depends on hardware DATA semantics. All register updates are read-modify-write under one raw spinlock, which serializes but can be hot for interrupt-heavy use. Wake is skipped through IRQ chip flags.

## Test/build signals
Build tests should include platform OF and chained IRQ support. Runtime tests should cover request/free DMSK changes, input and output direction, data set/get across bank boundaries, all five supported IRQ trigger types, invalid IRQ type rejection, parent IRQ dispatch over all 16 banks, and mask/ack/unmask behavior.
