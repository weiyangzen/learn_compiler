# Research: sources/linux/drivers/mfd/gateworks-gsc.c

## Purpose
This file is the I2C MFD core for the Gateworks System Controller. It wraps unreliable I2C register access with retries, creates a regmap and IRQ chip, exposes firmware and powerdown sysfs attributes, creates a dummy HWMON I2C device, and populates child devices from device tree.

## Important APIs/Data Structures
- Exported regmap bus callbacks `gsc_read()` and `gsc_write()` retry SMBus byte operations up to `I2C_RETRIES`.
- `gsc_regmap_bus` and `gsc_regmap_config` define the custom 8-bit regmap.
- `gsc_irqs` and `gsc_irq_chip` map pushbutton, key, EEPROM write-protect, GPIO, tamper, watchdog, and switch-hold events.
- Sysfs attributes expose `fw_version`, `fw_crc`, and write-only `powerdown`.
- `gsc_powerdown()` programs sleep duration and activation bits.

## Control Flow
Probe allocates `struct gsc_dev`, initializes regmap, reads firmware version/CRC, creates an I2C dummy device at `GSC_HWMON`, registers a shared low-triggered regmap IRQ chip, creates sysfs attributes, and populates OF children. Powerdown writes a little-endian second count to time registers, requests sleep address update, then activates sleep. Remove deletes the sysfs group.

## Dependencies
- I2C SMBus, regmap custom bus, regmap-irq, MFD/OF platform population, sysfs, unaligned helpers, and `linux/mfd/gsc.h`.

## Integration Points
- Device tree compatible `gw,gsc`.
- Child devices are described as child nodes and populated by `devm_of_platform_populate()`.
- HWMON functionality is exposed through an auxiliary I2C dummy client.
- IRQ children use the regmap IRQ domain.

## Risks
- `gsc_read()` and `gsc_write()` return 0 even after non-retryable SMBus errors, which can mask failed hardware access.
- Sysfs powerdown accepts any parsed long and does not report errors back through the write count.
- The GSC errata means register access reliability depends on retry behavior during ADC cycles.

## Test/Build Signals
- Build signal is the I2C driver named `gateworks-gsc`.
- Runtime probe should log controller version and firmware CRC.
- Tests should cover sysfs reads, powerdown programming, interrupt delivery, OF child population, and retry behavior under busy I2C conditions.
