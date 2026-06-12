# Research: sources/linux/drivers/mfd/kempld-core.c

## Purpose
This is the Kontron PLD MFD core driver. It detects Kontron PLD devices through DMI-created or ACPI-created platform devices, provides locked index/data register access helpers, exposes PLD metadata, and registers feature-dependent child devices.

## Important APIs/Data Structures
`struct kempld_device_data` stores IO mappings, mutex, PLD clock, device pointer, version info, and feature mask. `kempld_platform_data_generic` supplies IO resources and callbacks for hardware mutex, info collection, and cell registration. Exported helpers include `kempld_read8/16/32()`, `kempld_write8/16/32()`, `kempld_get_mutex()`, and `kempld_release_mutex()`.

## Control Flow
Module init optionally creates a platform device based on `force_device_id` or DMI matches, then registers the platform driver. Probe resolves platform data from ACPI or the created DMI device, maps the IO port pair, initializes state, and calls detection. Detection releases any stale hardware mutex, reads version/spec/feature registers, logs the PLD version, and creates child cells for I2C, watchdog, GPIO, and UART according to feature bits.

## Dependencies
It depends on platform devices, ACPI and DMI matching, IO port mapping, MFD core, sysfs attributes, mutexes, and Kontron PLD register definitions.

## Integration Points
Child drivers bind to `kempld-i2c`, `kempld-wdt`, `kempld-gpio`, and `kempld-uart`. Sysfs exposes `pld_version`, `pld_specification`, and `pld_type`.

## Risks
Hardware mutex acquisition can block while firmware holds the PLD. The driver intentionally avoids probing an ACPI-created device when a DMI-created platform device already exists.

## Test/Build Signals
Runtime signals include DMI or ACPI match, successful IO mapping, PLD version log, sysfs metadata, and child devices matching feature bits. Builds must resolve exported helper users in child drivers.
