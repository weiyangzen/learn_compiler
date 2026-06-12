# Research: sources/linux/drivers/spi/spi-altera-dfl.c

## Purpose
This file adapts the shared Altera SPI core to Intel FPGA Device Feature List hardware. It discovers the SPI core through a DFL feature, exposes indirect register access through regmap, configures SPI capabilities from hardware parameters, and creates a MAX10 BMC SPI device.

## Important APIs/Data Structures
- `indirect_regbus_cfg` supplies custom regmap read/write functions using DFL indirect access registers.
- `config_spi_host()` reads `SPI_CORE_PARAMETER` and fills `mode_bits`, `num_chipselect`, and `bits_per_word_mask`.
- `dfl_spi_altera_probe()` allocates and registers the SPI controller and creates board info for `m10-n5010` or `m10-d5005`.
- `dfl_spi_altera_ids` binds DFL feature ID `0xe`.

## Control Flow
Probe allocates a host, maps the DFL MMIO resource, reads hardware parameters, initializes an indirect regmap at the feature base, disables IRQ use, calls `altera_spi_init_host()`, registers the SPI host, and creates a single chip-select device for the MAX10 BMC. Indirect reads/writes trigger hardware operations and spin until the read/write bit clears or a timeout occurs.

## Dependencies
The file depends on the DFL bus, platform-style device resources, `regmap`, 64-bit MMIO accessors, and the shared Altera core from `linux/spi/altera.h`. Kconfig depends on `FPGA_DFL` and selects `SPI_ALTERA_CORE`.

## Integration Points
The wrapper uses the common Altera transfer engine but supplies a DFL-specific regmap. It also integrates with downstream MAX10 BMC protocol drivers by instantiating a SPI device with a fixed modalias and chip select.

## Risks
Indirect access timeouts return `-ETIME`; if they occur after controller registration, SPI transfers will fail through regmap errors. The board device uses fixed bus/chip-select/speed information, so platform variations need source changes or additional matching logic. The wrapper forces polling mode by setting `hw->irq = -EINVAL`.

## Test/Build Signals
Build requires `CONFIG_FPGA_DFL` and `SPI_ALTERA_CORE`. Runtime probe should log sensible chip-select count, bits-per-word mask, and mode bits from the parameter register. SPI device creation failures are logged but do not fail probe, which may leave a registered controller without the expected child device.
