# Research: sources/linux/drivers/mfd/tps6594-spi.c

## Purpose
This SPI transport driver supports LP8764, TPS65224, TPS652G1, TPS6593, and TPS6594 PMICs. It implements single-register paged SPI regmap access with optional CRC and delegates common setup to `tps6594_device_init()`.

## Important APIs/Data Structures
`enable_crc` is a module parameter. `tps6594_spi_reg_read()` encodes register and page/read bit into a two-byte command, reads one value byte plus optional CRC, and validates CRC when active. `tps6594_spi_reg_write()` writes register, page, value, and optional CRC. `tps6594_spi_regmap_config` uses custom `reg_read`/`reg_write`, single read/write mode, 16-bit registers, and a variant-selected volatile table.

## Control Flow
Probe allocates `struct tps6594`, stores SPI drvdata, records chip select as `tps->reg`, records IRQ, resolves chip ID from OF match data, switches volatile tables for TPS65224/TPS652G1, initializes custom regmap, populates the CRC table, and calls the shared core with the CRC request flag.

## Dependencies
The file depends on SPI, regmap custom callbacks, CRC8, OF device matching, module parameters, and the shared TPS6594 core/header.

## Integration Points
The compatible table mirrors the I2C frontend. The shared core receives chip ID, SPI-backed regmap, IRQ, and chip-select identity, then creates the variant-specific MFD children and IRQ domain.

## Risks
The static regmap config is mutated for TPS65224/TPS652G1 volatile ranges. SPI access is forced to single-register operations, so bulk regmap users pay per-register transfer cost. CRC validation failures surface as `-EIO` without retry. Bus mode and timing must be provided externally.

## Test/Build Signals
Signals include SPI/OF match, regmap initialization, CRC and non-CRC transfer tests, correct chip ID selection, and successful child-device creation by the shared core.
