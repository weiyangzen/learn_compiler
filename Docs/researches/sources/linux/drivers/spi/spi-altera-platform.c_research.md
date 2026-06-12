# Research: sources/linux/drivers/spi/spi-altera-platform.c

## Purpose
This file is the platform-bus wrapper for the shared Altera SPI core. It supports direct MMIO register access and a subdevice mode using a parent regmap and optional register offset.

## Important APIs/Data Structures
- `spi_altera_config` defines a 32-bit regmap over MMIO registers.
- `enum altera_spi_type` distinguishes normal platform devices from `subdev_spi_altera` devices.
- `altera_spi_probe()` fills `struct spi_controller` capabilities from platform data or defaults, wires register access, requests an optional IRQ, and registers the controller.
- Platform and OF match tables bind `"spi_altera"`, `"subdev_spi_altera"`, and `altr,spi-1.0` compatible strings.

## Control Flow
Probe allocates a host, sets `bus_num = -1`, applies platform data or default chip-select/mode/word-size limits, obtains either a parent regmap plus offset or a mapped MMIO regmap, calls `altera_spi_init_host()`, requests an optional IRQ using `altera_spi_irq()`, registers the controller, and optionally instantiates board-info SPI devices from platform data.

## Dependencies
The wrapper depends on platform devices, optional OF matching, regmap MMIO, `linux/spi/altera.h`, and exported symbols from `spi-altera-core.c`. Kconfig selects `SPI_ALTERA_CORE` and `REGMAP_MMIO`.

## Integration Points
This is the conventional platform integration path for Altera SPI IP. It hands all transfer behavior to the shared core and acts as the resource/configuration adapter for device tree or board-file platforms.

## Risks
The driver uses `spi_alloc_host()` with manual `spi_controller_put()` on early failure instead of fully devm-managed allocation. Defaults allow 16 chip selects and 1-16 bits per word when no platform data is present, so incorrect hardware descriptions may not be caught early. Subdevice mode depends on a parent regmap being present.

## Test/Build Signals
Compile should include the core object and the platform wrapper. Runtime logs report `regoff` and IRQ number. Testing should cover both IRQ and polling paths, board-info child creation, OF probing, and subdevice probing with a parent regmap.
