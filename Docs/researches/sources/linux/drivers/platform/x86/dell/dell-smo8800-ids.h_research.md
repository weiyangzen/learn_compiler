# Research: sources/linux/drivers/platform/x86/dell/dell-smo8800-ids.h

## Purpose
`dell-smo8800-ids.h` centralizes ACPI IDs for Dell SMO88xx freefall/accelerometer devices so the freefall misc driver and LIS3 I2C instantiation helper match the same hardware family.

## Important APIs/Data Structures
The key data is `smo8800_ids[]`, a `struct acpi_device_id` table covering `SMO8800`, `SMO8801`, `SMO8810`, `SMO8811`, `SMO8820`, `SMO8821`, `SMO8830`, and `SMO8831`. It exports the table to module metadata with `MODULE_DEVICE_TABLE(acpi, smo8800_ids)`.

## Control Flow
The header has no runtime logic. It supplies match data to platform/ACPI driver registration and to device lookup code.

## Dependencies
It includes module device-table and module headers.

## Integration Points
`dell-smo8800.c` uses the table as its platform driver's ACPI match table. `dell-lis3lv02d.c` uses it to find matching SMO88xx platform devices before instantiating an I2C accelerometer client.

## Risks
Adding or removing IDs changes hardware binding for both consumers. Since it is a header with `MODULE_DEVICE_TABLE`, including it from multiple modules intentionally emits module alias metadata for each module.

## Test/Build Signals
Build both `dell-smo8800` and `dell-lis3lv02d` under `CONFIG_DELL_SMO8800`. Runtime signal is ACPI autoload/bind on supported SMO88xx devices.
