# Research: sources/linux/drivers/platform/chrome/chromeos_pstore.c

## Purpose
This file instantiates a ChromeOS `ramoops` platform device for persistent crash logs. It uses a hardcoded legacy VGA memory range on older x86 Chromebooks or an ACPI-provided memory resource when available.

## Important APIs/Data Structures
`chromeos_ramoops_data` defines the ramoops memory layout, record sizes, console/ftrace/pmsg sizes, and max dump reason. `chromeos_pstore_dmi_table` identifies Chromebook-like systems. `ecc_size` is a module parameter that enables ECC parity data when positive.

## Control Flow
Module init optionally sets ECC size, probes ACPI ID `GOOG9999` for a memory resource, and registers the `ramoops` platform device if ACPI data was found or DMI matches a known ChromeOS system. Module exit unregisters the ramoops device.

## Dependencies
The file depends on DMI, platform devices, pstore/ramoops platform data, and optionally ACPI. Kconfig limits it to x86.

## Integration Points
It integrates with the pstore/ramoops driver by registering a `ramoops` platform device. Firmware integration is either ACPI resource reporting or preservation of the traditional `0xf00000-0x1000000` memory range across reboot.

## Risks
The hardcoded memory range is platform-specific and valid only for the matched systems. ACPI probing mutates global ramoops data before platform-device registration. Incorrect ECC size or memory range can make pstore unusable or overlap reserved memory.

## Test/Build Signals
Build is controlled by `CONFIG_CHROMEOS_PSTORE`. Runtime signals are DMI or ACPI detection, successful `ramoops` device registration, and persistence of console/crash data across reboot.
