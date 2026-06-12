# Research: sources/linux/drivers/gpio/gpio-xlp.c

## Purpose

This file implements the Netlogic/Broadcom XLP GPIO controller driver. It exposes up to 96 MMIO GPIOs and supports GPIO interrupts through per-bank enable, polarity, type, and status registers.

## Important APIs/Data Structures

`struct xlp_gpio_priv` stores the gpio chip, mapped base, parent IRQ, and spinlock. Register helpers `xlp_gpio_get_reg` and `xlp_gpio_set_reg` calculate the 32-bit register bank for a GPIO. IRQ callbacks include enable, disable, mask_ack, unmask, set_type, and the chained `xlp_gpio_generic_handler`. GPIO callbacks are direction input/output, get, and set.

## Control Flow

Probe maps the MMIO resource, initializes private state, sets up the gpio chip, obtains the parent IRQ, registers the gpio chip with IRQ support, and installs the chained handler. GPIO direction output sets the output-enable bit and writes the value; direction input clears output enable. IRQ type programming updates type and polarity registers. The chained handler reads interrupt status across banks and dispatches child interrupts.

## Dependencies

The driver depends on platform devices, ACPI matching, MMIO accessors, gpiolib, chained irq handling, spinlocks, and generic IRQ chip infrastructure. Register definitions assume three 32-line banks.

## Integration Points

It matches ACPI ID `"BRCM9006"` and registers as a platform driver. Consumers use the gpio chip and optional interrupt mappings under a parent platform IRQ. The driver sets a fixed maximum of 96 GPIO lines.

## Risks

Register bank calculations must stay aligned to 32-line banks. IRQ masking and acknowledge are coupled, so ordering mistakes can lose or retrigger interrupts. The interrupt base constants and ACPI-provided resources must match the platform firmware. Concurrent GPIO and IRQ register updates rely on the private spinlock.

## Test/Build Signals

Build signals include `MODULE_DEVICE_TABLE(acpi, xlp_gpio_acpi_match)`, `module_platform_driver(xlp_gpio_driver)`, and `MODULE_DESCRIPTION("Netlogic XLP GPIO Driver")`. Runtime checks should cover 96-line chip registration, direction/value operations, parent IRQ installation, level and edge IRQ type programming, and per-bank pending interrupt dispatch.
