# Research: sources/linux/drivers/greybus/Kconfig

## Purpose

This Kconfig file defines Greybus core support and two host-controller/front-end options. Greybus is a hardware protocol/application layer originally developed for modular phone systems and later tunneled over other buses.

## Important APIs/Data Structures

- `menuconfig GREYBUS` is a tristate option depending on `SYSFS`.
- `config GREYBUS_BEAGLEPLAY` enables the BeaglePlay Greybus driver and selects CRC, firmware loader, and firmware upload support.
- `config GREYBUS_ES2` enables the Toshiba ES3 USB Greybus host controller and depends on USB.

## Control Flow

- Enabling `GREYBUS` exposes child driver options.
- Kbuild uses these symbols to compile the Greybus core and optional host drivers.

## Dependencies

- Greybus core depends on sysfs.
- BeaglePlay depends on `SERIAL_DEV_BUS` and selects firmware/CRC helpers.
- ES2 depends on USB.
- The corresponding build rules are in `drivers/greybus/Makefile`.

## Integration Points

- Greybus core devices, interfaces, bundles, connections, and control protocol are compiled when `GREYBUS` is enabled.
- Optional transport drivers connect the core to BeaglePlay or ES2 hardware.

## Risks

- Optional drivers can be enabled as modules independently of built-in core choices only as allowed by Kconfig tristate resolution.
- Hardware help text names specific platforms; unsupported transports need new Kconfig entries.

## Test/Build Signals

- `CONFIG_GREYBUS=y/m` should build the Greybus core object.
- Enabling optional BeaglePlay or ES2 symbols should build `gb-beagleplay.o` or `gb-es2.o`.
- Missing dependency symbols prevent menu visibility or build inclusion.
