# Research: sources/linux/drivers/gpio/gpio-xgene-sb.c

## Purpose

This file implements the standby GPIO controller for AppliedMicro APM X-Gene platforms. It provides MMIO GPIO access for a default 22-line bank and supports a limited interrupt range, defaulting to six IRQ-capable pins starting at GPIO 8, through a custom irq domain.

## Important APIs/Data Structures

`struct xgene_gpio_sb` stores the gpio chip, mapped MPA register base, irq domain, parent IRQ data, pin and IRQ limits, and IRQ start offset. Register constants cover interrupt level, output enable, output data, input data, and selection registers. Key routines include `xgene_gpio_set_bit`, `xgene_gpio_sb_irq_set_type`, mask/unmask callbacks, `xgene_gpio_sb_to_irq`, irq-domain activate/deactivate/translate/alloc functions, and `xgene_gpio_sb_probe`.

## Control Flow

Probe maps the MMIO resource, reads optional firmware properties for gpio count, irq count, and irq start, initializes the gpio chip, obtains parent IRQ information, creates an irq domain, and registers the chip. GPIO bit updates perform read-modify-write on controller registers. `to_irq` validates that a GPIO lies in the interrupt-capable window. IRQ domain allocation maps child hwirqs to parent interrupts and installs the standby irq chip. Type programming sets level high or low behavior in the hardware interrupt level register.

## Dependencies

The driver depends on platform resources, OF and ACPI matching, gpiolib, MMIO accessors, irq domains, fwnode/firmware property parsing, parent IRQ resources, and generic irq chip helpers.

## Integration Points

It matches `"apm,xgene-gpio-sb"` and ACPI `"APMC0D15"`. GPIO consumers use the gpio chip, while IRQ consumers use a domain layered over parent platform IRQs. Firmware properties control non-default line and IRQ layout.

## Risks

Only a subset of GPIOs can generate interrupts; `to_irq` and domain translation must keep GPIO-to-hwirq math consistent. Parent IRQ resources must match the configured IRQ count. Interrupt type support is limited, and invalid types return errors. Firmware-provided counts can create bad mappings if inconsistent with hardware.

## Test/Build Signals

Build signals include `MODULE_DEVICE_TABLE(of, ...)`, `MODULE_DEVICE_TABLE(acpi, ...)`, `module_platform_driver(xgene_gpio_sb_driver)`, and `MODULE_DESCRIPTION("APM X-Gene GPIO Standby driver")`. Runtime checks should cover default and firmware-provided ngpio/nirq values, GPIO get/set/direction behavior, `to_irq` range rejection, irq-domain allocation, and level interrupt type programming.
