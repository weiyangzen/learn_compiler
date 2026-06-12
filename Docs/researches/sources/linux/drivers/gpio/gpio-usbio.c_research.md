# Research: sources/linux/drivers/gpio/gpio-usbio.c

## Purpose
This auxiliary-bus driver exposes Intel USBIO GPIO banks to gpiolib. It communicates with USBIO firmware/control transport for pin reads, writes, and configuration updates.

## Important APIs/Data Structures
`struct usbio_gpio_bank` stores per-pin cached config bytes and a firmware-provided bitmap. `struct usbio_gpio` stores a config mutex, bank array, gpiochip, and auxiliary device. Control messages use `struct usbio_gpio_rw` for read/write and `struct usbio_gpio_init` for configuration.

## Control Flow
Probe gets bank descriptors from platform data, allocates state, initializes the mutex, binds ACPI companion IDs, copies bank bitmaps, fills gpiochip callbacks, sets `ngpio` to the number of described banks times `USBIO_GPIOSPERBANK`, registers the gpiochip, and clears ACPI dependencies. Direction and pin configuration update the cached config under mutex and send `USBIO_GPIOCMD_INIT`. Reads and writes send `USBIO_GPIOCMD_READ` and `USBIO_GPIOCMD_WRITE`.

## Dependencies
It depends on the auxiliary bus, USBIO namespace/API, ACPI binding helpers, gpiolib, mutex cleanup helpers, and sleepable control messaging.

## Integration Points
The auxiliary ID is `usbio.usbio-gpio`, with ACPI HIDs including `INTC1007`, `INTC10B2`, `INTC10B5`, `INTC10D1`, and `INTC10E2`. The module imports namespace `USBIO`.

## Risks
Firmware bitmaps are warned about but not enforced; invalid pins remain usable. Direction state is based on cached config initialized to zero unless firmware descriptors or previous init populate it. Control-message size mismatches return `-EPROTO` only on reads.

## Test/Build Signals
Build requires USBIO headers/namespace and auxiliary bus support. Runtime tests should validate ACPI companion binding, bank bitmap warnings, read/write command payload sizes, config mutex serialization, pin bias/drive config, and dependency clearing.
