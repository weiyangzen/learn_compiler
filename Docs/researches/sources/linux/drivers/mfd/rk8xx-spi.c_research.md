# Research: sources/linux/drivers/mfd/rk8xx-spi.c

## Purpose

This file is the SPI transport frontend for the Rockchip RK806 PMIC. It implements RK806-specific SPI regmap bus operations, initializes a 16-bit-address regmap, and delegates common RK8xx setup to the shared core.

## Important APIs/Data Structures

- `RK806_CMD_WITH_SIZE()` builds RK806 read/write command bytes with CRC disabled and encoded payload length.
- `rk806_volatile_ranges[]` and `rk806_volatile_table` define volatile register ranges for the SPI regmap cache.
- `rk806_regmap_config_spi` uses 16-bit register addresses, 8-bit values, MAPLE cache, and the volatile table.
- `rk806_spi_bus_write()` emits a command byte followed by address and value bytes.
- `rk806_spi_bus_read()` emits a command byte plus two address bytes and reads the requested value bytes.

## Control Flow

- `rk8xx_spi_probe()` initializes a custom regmap over `rk806_regmap_bus_spi`.
- If regmap creation succeeds, it calls `rk8xx_probe()` with `RK806_ID`, the SPI IRQ, and the regmap.
- The SPI driver matches DT compatible `rockchip,rk806` and SPI ID `rk806`.
- Module registration uses `module_spi_driver()`.

## Dependencies

- Depends on SPI, regmap custom bus support, MFD core headers, RK808/RK806 register definitions, and the shared RK8xx core.
- Requires the PMIC IRQ to be supplied to the shared core.
- Only supports RK806 over SPI in this file.

## Integration Points

- The shared core treats this frontend the same as I2C after receiving a regmap and variant ID.
- Regmap bus callbacks encapsulate RK806 command framing so child/core code uses normal regmap reads and writes.
- The bus uses little-endian register formatting for the two address bytes.

## Risks

- Read/write value sizes are limited by `RK806_CMD_LEN_MSK + 1`; larger regmap transactions return `-EINVAL`.
- CRC is explicitly disabled in command construction, so this frontend assumes bus integrity or hardware configuration that does not require CRC.
- A malformed regmap transaction with count less than the two-byte address size would underflow `val_size`; current regmap callers are expected to honor the configured address size.
- This frontend supports only RK806, so adding another SPI RK8xx variant needs new command and config validation.

## Test/Build Signals

- Build signal: links against `rk8xx_probe()` and SPI/regmap APIs.
- Probe signal: regmap init failures report `Failed to init regmap`; success proceeds to shared RK806 child/IRQ setup.
- Bus signal: SPI traces should show one command byte plus two address bytes for reads and command plus address/value payload for writes.
- DT signal: only `rockchip,rk806` should bind this driver.
