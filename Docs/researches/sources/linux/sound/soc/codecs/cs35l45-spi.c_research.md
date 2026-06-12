# Research: sources/linux/sound/soc/codecs/cs35l45-spi.c

## Purpose
`cs35l45-spi.c` is the SPI bus binding for the CS35L45 ASoC amplifier driver. It sets SPI bus speed, creates the SPI regmap, records IRQ and bus type, and delegates common initialization/removal to the CS35L45 core.

## Important APIs/Data Structures
- `cs35l45_spi_probe()` allocates `struct cs35l45_private`, sets `spi->max_speed_hz` to `CS35L45_SPI_MAX_FREQ`, calls `spi_setup()`, initializes `cs35l45_spi_regmap`, stores `dev`, `irq`, and `CONTROL_BUS_SPI`, then calls `cs35l45_probe()`.
- `cs35l45_spi_remove()` calls `cs35l45_remove()`.
- OF match table supports `"cirrus,cs35l45"`.
- SPI ID table exposes `"cs35l45"`.
- `cs35l45_spi_driver` registers probe/remove and core PM ops.

## Control Flow
SPI probe allocates private data, configures the bus speed, calls `spi_setup()`, binds private data to the SPI device, builds the regmap, then transfers control to the core. The core handles regulators, reset, register patching, DSP, IRQs, runtime PM, and component registration. Removal only retrieves private data and invokes the core cleanup path.

## Dependencies
This file depends on Linux SPI, regmap, device/module APIs, and local `cs35l45.h`. It uses `cs35l45_spi_regmap` from `cs35l45-tables.c`, and `cs35l45_probe()`, `cs35l45_remove()`, and `cs35l45_pm_ops` from `cs35l45.c`.

## Integration Points
The module registers via `module_spi_driver()`. Device-tree and SPI modalias matching select this wrapper. The `CONTROL_BUS_SPI` value feeds hibernate wake-source setup in the core, distinguishing SPI wake from I2C wake.

## Risks
`spi_setup(spi)` is called without checking its return value, so an SPI setup failure could be masked until regmap I/O fails. SPI hibernate wake behavior depends on the core interpreting `bus_type` correctly. Missing or invalid IRQ metadata can limit fault handling.

## Test/Build Signals
Build signals include SPI module compilation and namespace import resolution. Runtime validation should include SPI enumeration, successful register reads through the SPI regmap, hibernate enter/exit over SPI, remove cleanup, and PM callbacks through `cs35l45_pm_ops`.
