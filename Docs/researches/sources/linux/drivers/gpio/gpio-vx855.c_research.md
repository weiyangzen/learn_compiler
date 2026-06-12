# Research: sources/linux/drivers/gpio/gpio-vx855.c

## Purpose

This file implements GPIO support for the VIA VX855 southbridge. The hardware exposes separate input-only GPI pins, output-only GPO pins, and open-drain GPIO pins. The driver flattens those groups into one 42-line gpiolib chip and performs port I/O against GPI and GPO register resources supplied by the VX855 MFD platform device.

## Important APIs/Data Structures

`struct vx855_gpio` embeds the gpio chip, a spinlock, and the two I/O port addresses. Helper functions map logical offsets to hardware bit positions: `gpi_i_bit`, `gpo_o_bit`, `gpio_i_bit`, and `gpio_o_bit`. GPIO callbacks are `vx855gpio_direction_input`, `vx855gpio_direction_output`, `vx855gpio_get`, `vx855gpio_set`, and `vx855gpio_set_config`. `vx855gpio_names` supplies stable labels for all lines.

## Control Flow

Probe obtains two I/O resources, allocates state, stores the GPI and GPO base addresses, initializes the lock, requests both I/O regions on a best-effort basis, fills the gpio chip in `vx855gpio_gpio_setup`, and registers it with `devm_gpiochip_add_data`. Reads choose the correct register based on line group. Writes and open-drain input emulation update the output register under the spinlock.

## Dependencies

The driver depends on platform resources, gpiolib, legacy port I/O helpers `inl` and `outl`, spinlocks, resource reservation helpers, PCI-related platform setup through the parent MFD, and pin configuration constants for push-pull and open-drain validation.

## Integration Points

It binds platform devices named `"vx855_gpio"` and expects the VX855 MFD driver to instantiate the child device. Consumers interact with a single gpio chip labelled `"VX855 South Bridge"`, with named lines for GPI, GPO, and GPIO groups. ACPI can already own parts of the I/O range, so the driver warns but continues if `devm_request_region` fails.

## Risks

Direction semantics are hardware-specific: true GPI lines cannot become outputs, true GPO lines cannot become inputs, and GPIO lines emulate input mode by driving open drain high. The chip uses `base = 0`, which can collide with expectations in systems that prefer dynamic bases. Continuing after busy I/O-region reservations is intentional for ACPI coexistence but increases the need to avoid conflicting firmware control.

## Test/Build Signals

Build signals include `module_platform_driver(vx855gpio_driver)`, `MODULE_ALIAS("platform:vx855_gpio")`, and `MODULE_DESCRIPTION("GPIO driver for the VIA VX855 chipset")`. Runtime signals are successful acquisition of two I/O resources, warnings for ACPI-owned regions, correct line count of 42, set_config acceptance for push-pull GPO and open-drain GPIO, and `-EINVAL` or `-EPERM` for impossible directions.
