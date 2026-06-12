# Research: sources/linux/drivers/misc/eeprom/eeprom_93xx46.c

## Purpose

This file implements an SPI driver for 93xx46-family Microwire EEPROMs, including AT93C46/56/66 and selected vendor variants. It exposes the EEPROM contents through the NVMEM provider API and optionally adds a sysfs `erase` control for writable devices.

## Important APIs/Data Structures

- `struct eeprom_93xx46_platform_data` carries parsed firmware configuration: address width, read-only flag, EEPROM size flags, quirks, and an optional `select` GPIO.
- `struct eeprom_93xx46_devtype_data` maps OF/SPI IDs to size and quirk metadata.
- `struct eeprom_93xx46_dev` is the per-device runtime state containing the `spi_device`, platform data, mutex, NVMEM config/device, computed address length, and byte size.
- NVMEM hooks are `eeprom_93xx46_read()` and `eeprom_93xx46_write()`.
- Sysfs erase support is implemented by `erase_store()` and `DEVICE_ATTR_WO(erase)`.
- Quirk helpers handle single-word reads, extended instruction length, and an extra read cycle.

## Control Flow

- Probe starts in `eeprom_93xx46_probe()`, which calls `eeprom_93xx46_probe_fw()` to parse `data-size`, `read-only`, match-data size flags, match-data quirks, and the optional `select` GPIO.
- Probe computes total byte size from `EE_SIZE1K`, `EE_SIZE2K`, or `EE_SIZE4K`, then computes address length differently for 8-bit and 16-bit data organization.
- The driver registers an NVMEM EEPROM provider with root-only compatibility access. Read-only firmware state is passed into `nvmem_config.read_only`.
- Reads build an SPI message containing an opcode/address phase and a data phase. The driver asserts the optional select GPIO, holds a mutex around the bus operation, and loops for devices that only support single-word reads.
- Writes first issue erase/write-enable through `eeprom_93xx46_ew()`, then write byte or word chunks through `eeprom_93xx46_write_word()`, then issue erase/write-disable.
- A writable device gets a sysfs `erase` file. Writing a true value enables erase/write, sends an erase-all command via `eeprom_93xx46_eral()`, and disables erase/write again.
- Remove only tears down the writable-device sysfs attribute because all main resources are devm-managed.

## Dependencies

- Linux SPI core for `spi_sync()`, SPI device matching, and `module_spi_driver()`.
- NVMEM provider framework for EEPROM content exposure.
- Firmware property helpers for `data-size` and `read-only`.
- GPIO descriptor API for the optional chip/select output.
- Kernel mutex, delay, logging, and bit helper APIs.

## Integration Points

- Device tree compatible strings such as `atmel,at93c46`, `atmel,at93c46d`, `atmel,at93c56`, `atmel,at93c66`, and `microchip,93lc46b` select size and quirks.
- SPI modalias IDs provide non-OF matching for the same family.
- NVMEM consumers can read and, when not read-only, write EEPROM cells through the registered provider.
- The optional `erase` sysfs file is a direct administrative integration point outside NVMEM.

## Risks

- Address-width configuration is mandatory and easy to misdescribe; the same physical EEPROM can be wired for 8-bit or 16-bit organization.
- Write operations force even byte counts on 16-bit devices; odd trailing bytes are silently dropped after truncation.
- `eeprom_93xx46_read()` computes `nbytes` for single-word quirks but sets the receive transfer length to the remaining `count`, so this path depends on the target/controller tolerating the requested transfer shape.
- Erase-all is exposed through a simple sysfs boolean on writable devices and is destructive.
- Timing is fixed with small `ndelay()` and `mdelay(6)` waits rather than device-ready polling.

## Test/Build Signals

- Build signal: enabled through the SPI driver object and depends on SPI plus NVMEM provider APIs.
- Probe signal: logs the organization width, byte size, and read-only state.
- Runtime read/write signal: NVMEM byte reads, NVMEM writes, and sysfs erase should exercise opcode/address generation, GPIO select handling, and write-enable sequencing.
- Error signal: probe fails on missing/invalid `data-size`, missing size flags, missing address type, GPIO errors, or NVMEM registration failure.
