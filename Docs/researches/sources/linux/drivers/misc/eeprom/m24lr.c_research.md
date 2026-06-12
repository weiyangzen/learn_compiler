# Research: sources/linux/drivers/misc/eeprom/m24lr.c

## Purpose

This file implements an I2C driver for STMicroelectronics M24LR RFID/NFC EEPROM chips. It exposes the EEPROM through NVMEM and provides sysfs controls for the system parameter sector, password operations, UID, and sector count.

## Important APIs/Data Structures

- `struct m24lr_chip` describes per-variant limits: system-sector size, write page size, and EEPROM size.
- `struct m24lr` stores the UID, selected chip geometry, control and EEPROM regmaps, and a mutex.
- Variant descriptors cover `m24lr04e-r`, `m24lr16e-r`, and `m24lr64e-r`.
- `m24lr_regmap_read()` and `m24lr_regmap_write()` wrap regmap bulk operations with retry loops.
- `m24lr_read()` and `m24lr_write()` select either the control-sector regmap or EEPROM regmap.
- NVMEM hooks are `m24lr_nvmem_read()` and `m24lr_nvmem_write()`.
- Sysfs entries include binary `sss`, write-only `new_pass`, write-only `unlock`, read-only `uid`, and read-only `total_sectors`.

## Control Flow

- Probe verifies raw I2C support, identifies the chip from OF/I2C/ACPI match data, and reads a two-entry `reg` property.
- The first I2C address is used for the control/system parameter sector; probe creates a dummy I2C client for the second address to access EEPROM contents.
- Probe initializes a cached control regmap and a separate EEPROM regmap, then registers an NVMEM EEPROM provider backed by the EEPROM regmap.
- Probe creates the `sss` binary sysfs file, stores the driver pointer in the attribute, and reads the device UID from control register address 2324.
- Generic read/write helpers serialize access with `m24lr->lock`. Writes split requests at page boundaries according to `page_size`.
- Password sysfs handlers parse a hex password, duplicate it around a command byte, and write the 9-byte authentication/update sequence to control register 2304.
- Remove only removes the binary `sss` sysfs file; devm resources handle the rest.

## Dependencies

- Linux I2C core and dummy-device creation for the second chip address.
- Regmap for both control and EEPROM address spaces.
- NVMEM provider framework for EEPROM exposure.
- Firmware matching through OF, I2C ID tables, and ACPI match data.
- Sysfs attribute groups and binary attributes.

## Integration Points

- OF compatible strings `st,m24lr04e-r`, `st,m24lr16e-r`, and `st,m24lr64e-r` select device geometry.
- Device tree must provide two I2C addresses in `reg`, one for control and one for EEPROM.
- NVMEM consumers access EEPROM bytes through the registered provider.
- User space controls system-sector bytes through the `sss` binary sysfs file and password operations through `new_pass` and `unlock`.
- `uid` and `total_sectors` sysfs files provide read-only identity/geometry information.

## Risks

- `m24lr_write()` indexes the source buffer as `buf + offset`; because `offset` is also the device register offset, nonzero writes may read past the caller's buffer rather than using the current buffer position.
- The binary `bin_attr_sss` object is global and its `size`/`private` fields are rewritten at probe, which is unsafe if multiple devices are bound concurrently.
- Password parsing accepts at most eight hex characters and writes fixed register 2304, so it is tightly coupled to the chip's password command layout.
- NVMEM writes reject zero length while reads treat zero length as success; callers may observe asymmetric behavior.
- Retry loops depend on a fixed 25 ms timeout and 1-2 ms sleep, which may not fit all bus/device timing conditions.

## Test/Build Signals

- Build signal: requires I2C, regmap, NVMEM provider, and OF support used by the driver.
- Probe signal: successful probe reads UID and creates NVMEM plus `sss` sysfs.
- Runtime signal: NVMEM read/write over page boundaries exercises retry and page chunking.
- Sysfs signal: reading `uid`, reading/writing `sss`, and writing `unlock`/`new_pass` cover the control-sector path.
- Error signal: missing two-address `reg`, absent match data, failed dummy client creation, failed regmap setup, or UID read failure aborts probe.
