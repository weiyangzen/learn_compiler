# Research: sources/linux/drivers/usb/common/Kconfig

## Purpose
This Kconfig file defines common USB support symbols shared by host and gadget-side code, plus optional USB activity LED triggers, the ULPI bus, and the GPIO-based USB connector detector.

## Important APIs and Data Structures
The symbols are `USB_COMMON`, `USB_LED_TRIG`, `USB_ULPI_BUS`, and `USB_CONN_GPIO`. `USB_COMMON` is the base tristate. `USB_LED_TRIG` is a bool gated by LED class and trigger support. `USB_ULPI_BUS` is a tristate that selects `USB_COMMON`. `USB_CONN_GPIO` is a tristate that depends on GPIOLIB and selects USB role-switch and power-supply support.

## Control Flow
During configuration, enabling ULPI or either USB host/gadget stack pulls in common support through dependency chains. Selecting LED triggers adds activity trigger objects only when LED infrastructure is present. Selecting the GPIO connector driver enables the role-switch and power-supply dependencies needed by its runtime driver.

## Dependencies
The file depends on Kconfig symbols from LEDS, USB role switching, power supply, GPIOLIB, and the broader USB configuration tree. It is consumed by the common USB Makefile to choose which objects become part of `usb-common`, `ulpi`, or `usb-conn-gpio`.

## Integration Points
`USB_COMMON` feeds `drivers/usb/common/Makefile`. `USB_ULPI_BUS` enables the ULPI bus used by controller drivers that expose ULPI register access. `USB_CONN_GPIO` enables a platform driver for connector detection and role switching. `USB_LED_TRIG` adds host/gadget activity LED triggers exported to other USB code.

## Risks
Configuration visibility is intentionally minimal for `USB_COMMON`; missing selects elsewhere can silently omit shared helpers. `USB_CONN_GPIO` selects role-switch and power-supply support, so platforms must still provide the actual role switch and GPIO descriptions. LED trigger support only builds when all LED prerequisites are enabled.

## Test and Build Signals
Build signals are `usb-common.o`, optional `led.o`, `ulpi.o`, and `usb-conn-gpio.o` being selected as expected. Configuration tests should check that ULPI selects common support and that GPIO connector selection also enables `USB_ROLE_SWITCH` and `POWER_SUPPLY`.
