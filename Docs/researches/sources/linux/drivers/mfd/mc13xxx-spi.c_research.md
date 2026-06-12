# Research: sources/linux/drivers/mfd/mc13xxx-spi.c

## Purpose
This file is the SPI transport driver for MC13783, MC13892, and MC34708 PMIC variants. It implements a custom regmap bus to avoid generic regmap-spi chip-select behavior that can corrupt MC13783 transfers on affected controllers.

## Important APIs and Data Structures
`mc13xxx_device_id[]` and `mc13xxx_dt_ids[]` map SPI/OF IDs to variants. `mc13xxx_regmap_spi_config` describes 7-bit registers, one pad bit, 24-bit values, a write flag of `0x80`, and single-transfer access. `regmap_mc13xxx_bus` uses `mc13xxx_spi_read()` and `mc13xxx_spi_write()` for bus operations.

## Control Flow
Probe allocates `struct mc13xxx`, sets SPI mode to mode 0 with active-high chip select, sets a default 26 MHz maximum speed if none is provided, runs `spi_setup()`, initializes regmap with the custom bus, resolves the variant, and calls `mc13xxx_common_init()`. Read operations send one 4-byte transfer and copy the last three bytes as the 24-bit register value. Write operations require a 4-byte payload and intentionally double-write audio codec/DAC registers as an errata workaround. Remove calls `mc13xxx_common_exit()`.

## Dependencies
The file depends on SPI, regmap, private `mc13xxx.h`, public MC13xxx definitions, and common initialization in `mc13xxx-core.c`.

## Integration Points
The SPI transport is the only listed transport that supports MC13783. All child device and IRQ setup is delegated to the common core after the bus-specific regmap is ready.

## Risks
The custom bus only supports exact 1-byte register and 3-byte value reads plus 4-byte writes; unexpected regmap bulk operations return `-ENOTSUPP`. The audio errata workaround performs an extra write without checking the first result. Active-high chip select and default speed are forced in probe and may conflict with board expectations if firmware data is wrong.

## Test and Build Signals
Build with SPI and MC13xxx SPI support. Runtime validation should include revision read, child creation, register read/write under the single-transfer workaround, and audio register writes on MC13783 hardware if available.
