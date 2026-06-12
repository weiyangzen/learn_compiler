# Research: sources/linux/drivers/mfd/cs40l50-spi.c

## Purpose
This file is the SPI transport wrapper for the CS40L50 MFD core. It mirrors the I2C wrapper but uses SPI driver data and `devm_regmap_init_spi()` to provide the common core with a bus-specific register-access backend.

## Important APIs and Data Structures
`cs40l50_spi_probe()` allocates `struct cs40l50`, stores it with `spi_set_drvdata()`, fills `dev` and `irq`, creates a SPI regmap from the exported `cs40l50_regmap`, and calls `cs40l50_probe()`. `cs40l50_spi_remove()` retrieves state through `spi_get_drvdata()` and calls `cs40l50_remove()`.

The module declares a SPI device ID table containing `"cs40l50"` and an OF match table for `"cirrus,cs40l50"`. `cs40l50_spi_driver` registers the common PM ops and probe/remove callbacks through `module_spi_driver()`.

## Control Flow
On match, probe performs managed state allocation, binds the state to the SPI device, copies the IRQ number, and initializes the regmap. If the regmap cannot be created, probe returns the managed error. Otherwise control transfers to the common CS40L50 core for power sequencing, DSP setup, IRQ setup, firmware loading, runtime PM, and MFD child registration.

Removal delegates to the common remove path, while managed allocation and regmap resources are released by the driver core.

## Dependencies
The wrapper depends on the Linux SPI subsystem, regmap SPI support, module device tables, and `<linux/mfd/cs40l50.h>` for shared state and exported core interfaces. It also depends on the common core being built so the shared regmap config and PM ops are available.

## Integration Points
SPI device matching can occur by SPI modalias or device tree compatible string. The wrapper is intentionally thin: transport details stop at regmap construction, while all chip-specific behavior is centralized in `cs40l50-core.c`. The parent IRQ supplied by `spi->irq` is consumed later by the core regmap IRQ chip.

## Risks
The SPI wrapper relies entirely on `cs40l50_regmap` for register width, stride, and endian handling; transport framing errors will surface as failed ID reads or DSP setup. As with I2C, a missing or incorrect IRQ is not checked locally and will fail in the common IRQ path. No SPI-specific remove operations are present, so all cleanup assumptions must hold in the common core and devres.

## Test/Build Signals
Build signals include successful module registration with SPI and linkage against common CS40L50 symbols. Runtime signals include SPI device matching, successful SPI regmap creation, valid chip ID reads in the common probe, IRQ registration, firmware load, and creation of CS40L50 MFD children.
