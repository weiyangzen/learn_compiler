# Research: sources/linux/drivers/hwmon/sbtsi_temp.c

## Purpose
This I2C hwmon driver supports AMD SB-TSI temperature sensors exposed through SMBus byte registers. It reports current temperature and writable high/low temperature limits, handling default and extended temperature ranges.

## Important APIs/Data Structures
- `struct sbtsi_data` stores the client and configuration-derived `ext_range_mode` plus `read_order`.
- `sbtsi_reg_to_mc()` and `sbtsi_mc_to_reg()` convert integer/decimal register pairs to and from millidegrees Celsius.
- Register constants identify current, min, max, config, and decimal registers.
- `sbtsi_chip_info` exposes a temp channel with input, min, max, and thermal-zone registration.

## Control Flow
Probe allocates state, reads `SBTSI_REG_CONFIG`, extracts extended-range and read-order bits, and registers hwmon. Reads select the appropriate integer and decimal registers; current-temperature reads follow the configured atomic read order, then convert and apply extended-range offset. Writes clamp adjusted temperatures to the supported encoded range and write integer then decimal limit registers.

## Dependencies
The driver depends on I2C SMBus byte operations, bitfield helpers, hwmon, and OF/I2C matching.

## Integration Points
Hwmon exposes `temp1_input`, `temp1_min`, `temp1_max`, and chip thermal-zone registration. OF compatible `amd,sbtsi` and I2C ID `sbtsi` bind the driver.

## Risks
Limit writes are not protected by a mutex, so concurrent sysfs writes could interleave integer/decimal register updates. The extended-range adjustment shifts user-visible values while encoded limits remain 0..255.875 C. Read order matters for atomic current temperature and depends entirely on the config bit.

## Test/Build Signals
Build should include hwmon and I2C. Runtime tests should cover both read-order modes, extended-range offset, min/max writes and clamping, error returns from each SMBus byte access, and thermal-zone registration visibility.
