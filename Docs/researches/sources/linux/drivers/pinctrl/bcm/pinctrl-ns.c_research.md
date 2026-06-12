# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-ns.c

## Purpose
This file implements the Broadcom Northstar pinmux controller for BCM4708, BCM4709, and BCM53012 chipsets. It exposes chipset-filtered pins, groups, and functions backed by the `cru_gpio_control` register.

## Important APIs/Data Structures
`struct ns_pinctrl` stores device state, mapped register base, chipset flag, registered pinctrl device, and mutable descriptor. `struct ns_pinctrl_group` and `struct ns_pinctrl_function` include chipset masks so probe can expose only valid entries for the matched SoC. Static pin arrays define groups such as SPI, I2C, MDIO, PWM, UART, and SDIO control pins.

## Control Flow
`ns_pinctrl_probe()` gets the chipset flag from OF match data, maps the named `cru_gpio_control` resource, copies the base descriptor, filters the static pin descriptor table into a runtime descriptor, registers pinctrl, then adds matching groups and functions with generic helpers. `ns_pinctrl_set_mux()` retrieves the selected generic group, builds a bitmask of all pins in that group, clears those bits in the CRU GPIO control register, and writes the result back.

## Dependencies
The driver depends on platform resources, OF match data, Linux pinctrl generic group/function helpers, pinconf-generic group DT mapping, and MMIO accessors. It includes pinctrl internal headers for generic add/get helpers.

## Integration Points
The OF compatibles are `brcm,bcm4708-pinmux`, `brcm,bcm4709-pinmux`, and `brcm,bcm53012-pinmux`. Pinctrl consumers select named peripheral groups/functions; the driver filters unsupported choices at probe by chipset flag rather than exposing one universal table.

## Risks
The set-mux operation only clears bits for selected pins, so the hardware convention is that clearing selects the alternate function; any function requiring set bits would need new logic. Chipset masks must be accurate for pins, groups, and functions together, or consumers may see functions with missing pins. The named resource `cru_gpio_control` is required; DT naming mistakes fail probe.

## Test/Build Signals
The driver uses `module_platform_driver(ns_pinctrl_driver)` and exports an OF module table. Build signals include generic pinctrl helper compatibility. Runtime signals include successful probe for each chipset compatible, correct filtering of descriptor pins/groups/functions, and observed CRU register bit clearing when a mux group is selected.
