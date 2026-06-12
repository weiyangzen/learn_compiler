# Research: sources/linux/drivers/platform/chrome/chromeos_laptop.c

## Purpose
This legacy ChromeOS laptop driver instantiates missing I2C/SMBus peripherals and augments incomplete ACPI-described clients with software-node properties. It targets older Chromebooks whose touchpads, touchscreens, and light sensors were not fully described by firmware.

## Important APIs/Data Structures
`struct i2c_peripheral` describes board info, alternate probe address, DMI IRQ source, adapter type, PCI device ID, optional properties, and created client. `struct acpi_peripheral` describes ACPI HID plus a software node. `struct chromeos_laptop` groups I2C and ACPI peripheral lists. `chromeos_laptop_dmi_table` maps DMI systems to one of the static peripheral sets.

## Control Flow
Module init finds the first matching DMI entry, deep-copies its peripheral definitions, prepares IRQ resources and software nodes, registers an I2C bus notifier, then scans existing I2C devices. When an adapter appears, `chromeos_laptop_check_adapter()` matches by adapter name and optional PCI ID and instantiates missing clients. When an ACPI-backed client appears, `chromeos_laptop_adjust_client()` adds software-node properties and reprobes it. Exit unregisters the notifier, unregisters created clients, removes software nodes, and frees copied data.

## Dependencies
It depends on DMI, I2C core notifiers, ACPI device matching, software nodes/properties, PCI IDs, IRQ resources, and board-specific I2C driver names such as `cyapa`, `elan_i2c`, `atmel_mxt_ts`, `isl29018`, and `tsl2583`.

## Integration Points
The driver integrates with DMI product/vendor matching, DMI onboard-device IRQ records, I2C adapter names, ACPI HIDs `ATML0000` and `ATML0001`, and device properties such as `compatible` and `linux,gpio-keymap`. It is built by `CONFIG_CHROMEOS_LAPTOP`.

## Risks
Adapter matching by string prefix is fragile. DMI data must provide expected onboard IRQ names when `dmi_name` is set. `cros_laptop` is global, so the driver assumes one active platform profile. The broad generic Google DMI match must be filtered by actual ACPI peripheral presence to avoid unnecessary work.

## Test/Build Signals
Build requires x86, I2C, and DMI. Runtime signals include DMI match debug logs, creation of expected I2C clients on adapter registration, software-node property attachment to ACPI clients, and successful reprobe of Atmel devices after properties are added.
