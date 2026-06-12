# Research: sources/linux/drivers/platform/chrome/chromeos_acpi.c

## Purpose
This file implements a ChromeOS ACPI platform driver that exposes firmware-provided ChromeOS ACPI package data as read-only sysfs attributes.

## Important APIs/Data Structures
Macros `DEV_ATTR()` and `GPIO_ATTR_GROUP()` generate device attributes and GPIO attribute groups. `chromeos_acpi_handle_package()` formats ACPI integer, string, and buffer objects for sysfs. `chromeos_acpi_evaluate_method()` evaluates named ACPI methods such as `BINF`, `GPIO`, `FRID`, `FWID`, `HWID`, `VDAT`, and others.

## Control Flow
On probe, the driver evaluates the `GPIO` ACPI method to count GPIO package groups. Sysfs reads parse attribute names into ACPI method names and package indexes, evaluate the ACPI method, select the requested package element, and render it as text or a hex dump. Up to eight GPIO groups are defined statically and hidden at runtime when absent.

## Dependencies
The driver depends on ACPI, platform driver, sysfs attribute groups, and kernel hex-dump helpers. Its Kconfig requires ACPI.

## Integration Points
It binds to ACPI IDs `GGL0001` and `GOOG0016`. User space consumes the exported sysfs files under the platform device. Firmware controls the available methods and package shapes.

## Risks
The file uses a global `chromeos_acpi_gpio_groups`, so multiple devices would share visibility state. Buffer output is capped at one page and truncates large ACPI buffers. Unsupported ACPI object types return `-EINVAL`.

## Test/Build Signals
Build is controlled by `CONFIG_CHROMEOS_ACPI`. Runtime signals are successful binding to a matching ACPI device, correct sysfs file visibility, and valid formatted reads for integer, string, buffer, and GPIO package content.
