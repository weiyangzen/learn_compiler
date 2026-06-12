# Research: sources/linux/drivers/gpio/gpio-xgene.c

## Purpose

This file provides the main APM X-Gene GPIO controller driver. It exposes up to 48 GPIOs arranged as three 16-line banks, with MMIO registers for data, output set, and direction. It supports platform power management by saving and restoring direction and output state.

## Important APIs/Data Structures

`struct xgene_gpio` contains the gpio chip, mapped base, shadow registers for PM restore, and a spinlock protecting read-modify-write sequences. Register helpers use `GPIO_BIT_OFFSET` and `GPIO_BANK_OFFSET` for banked addressing. GPIO callbacks are `xgene_gpio_get`, `xgene_gpio_set`, `xgene_gpio_get_direction`, `xgene_gpio_dir_in`, and `xgene_gpio_dir_out`. PM callbacks are `xgene_gpio_suspend` and `xgene_gpio_resume`.

## Control Flow

Probe maps the MMIO resource, allocates state, initializes the gpio chip with dynamic base and platform line count, initializes the lock, and registers the chip. Get reads the data register. Set updates the output state register under lock. Direction input and output update the direction register, with output direction also setting the initial value. Suspend snapshots relevant bank registers, and resume restores them.

## Dependencies

The driver depends on platform devices, OF and ACPI matching, MMIO accessors, gpiolib, spinlocks, device property resources, and simple device PM operations. It is built in through `builtin_platform_driver`.

## Integration Points

It matches OF `"apm,xgene-gpio"` and ACPI `"APMC0D14"`. It registers as a platform GPIO provider with no local IRQ support. Power management integrates through `DEFINE_SIMPLE_DEV_PM_OPS`.

## Risks

All direction and output updates are read-modify-write operations and rely on the spinlock for consistency. The driver assumes the banked register layout and maximum GPIO count match the firmware description. PM restore must preserve only state that was saved; missed registers would leave pins in reset defaults after resume.

## Test/Build Signals

Build signals are the OF/ACPI match tables, `builtin_platform_driver(xgene_gpio_driver)`, and `MODULE_DESCRIPTION` by implication from the source registration metadata. Runtime checks should cover up to 48-line registration, bank offset calculations, direction query, output set behavior, and suspend/resume state restoration.
