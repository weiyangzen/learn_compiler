# Research: sources/linux/drivers/gpio/gpio-xgs-iproc.c

## Purpose

This file implements GPIO support for Broadcom XGS iProc controllers. It exposes an MMIO GPIO bank through the generic bgpio helper and provides IRQ support using controller interrupt status, mask, level, event, and edge registers.

## Important APIs/Data Structures

`struct iproc_gpio_chip` embeds a `struct gpio_chip`, stores the MMIO base, lock, parent IRQ, and number of GPIOs. GPIO operations are mostly supplied by `bgpio_init`. IRQ functions include `iproc_gpio_irq_ack`, `iproc_gpio_irq_mask`, `iproc_gpio_irq_unmask`, `iproc_gpio_irq_set_type`, `iproc_gpio_irq_handler`, and `iproc_gpio_irq_print_chip`. The immutable `iproc_gpio_irq_chip` exposes these to gpiolib.

## Control Flow

Probe maps the MMIO resource, reads the GPIO count, initializes the lock, calls `bgpio_init` with DIN, DOUT, and OUT_EN registers, sets chip metadata, obtains the parent IRQ, attaches the gpio irq chip, requests the chained handler, and registers the chip. IRQ type programming selects level or edge behavior and polarity/event bits. The parent handler reads interrupt status, filters pending GPIO bits, and dispatches child interrupts through the gpio irq domain.

## Dependencies

The driver depends on platform resources, OF matching, gpiolib, `gpio/generic.h`, MMIO accessors, chained IRQ handling, spinlocks, seq_file, and generic IRQ flow handlers.

## Integration Points

It binds `"brcm,iproc-gpio"` compatible devices. The GPIO provider uses bgpio for basic line operations, while interrupt consumers use gpiolib's nested irq domain backed by the controller's single parent interrupt.

## Risks

IRQ mask/unmask and type programming manipulate shared interrupt registers, so lock coverage is important. Unsupported or mismatched interrupt types can program the wrong level/event/edge combination. The handler depends on status and mask bits matching the GPIO count; bad firmware `ngpios` values can expose invalid bits.

## Test/Build Signals

Build signals include `MODULE_DEVICE_TABLE(of, bcm_iproc_gpio_of_match)`, `module_platform_driver(bcm_iproc_gpio_driver)`, and `MODULE_DESCRIPTION("XGS IPROC GPIO driver")`. Runtime checks should validate bgpio registration, parent IRQ request and removal, interrupt mask/unmask, edge and level type programming, and child interrupt dispatch for pending bits.
