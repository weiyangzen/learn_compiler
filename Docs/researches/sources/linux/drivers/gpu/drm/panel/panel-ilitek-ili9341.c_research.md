# Research: sources/linux/drivers/gpu/drm/panel/panel-ilitek-ili9341.c

## Purpose
This file implements an SPI-control plus DPI-output DRM panel driver for the Ilitek ILI9341 controller, focused on the STM32F429 discovery panel compatible `st,sf-tc240t-9370-t`.

## Important APIs/data structures
`struct ili9341_config` holds the fixed display mode and the full controller register payloads for power, timing, VCOM, address mode, RGB interface, pixel format, and gamma. `struct ili9341` stores the config, DRM panel, reset and D/C GPIOs, MIPI DBI transport, max SPI speed, and three supplies.

Control writes use `mipi_dbi_command` and `mipi_dbi_command_stackbuf` after `mipi_dbi_spi_init`. DRM callbacks are `ili9341_dpi_prepare`, `ili9341_dpi_enable`, `ili9341_dpi_disable`, `ili9341_dpi_unprepare`, and `ili9341_dpi_get_modes`.

## Control flow
Top-level probe obtains optional reset and D/C GPIOs, then calls `ili9341_dpi_probe`. The DPI probe allocates the panel and DBI object, gets `vci`, `vddi`, and `vddi-led`, initializes MIPI DBI over SPI, stores the match config, and registers the panel.

Prepare powers on by asserting reset, enabling regulators, waiting, deasserting reset, and running `ili9341_dpi_init`. Initialization writes the config-backed controller sequence, exits sleep, waits, turns the display on, and starts memory write. Enable/disable send display-on/off DCS commands. Unprepare powers off and disables regulators. Mode reporting duplicates the config mode and derives bus flags and sync polarities from the RGB interface bits.

## Dependencies
The driver depends on SPI, MIPI DBI helpers, DRM panel and mode APIs, GPIO, regulators, OF/device match data, and MIPI DCS constants.

## Integration points
The SPI bus is the command channel and the DRM connector type is DPI. The board must provide the exact compatible and supplies, plus reset and D/C GPIOs when needed. The display controller receives the mode, bus flags, and sync polarities generated from `ili9341_stm32f429_disco_data`.

## Risks
The config is board-specific and the probe rejects devices without match data. The DBI command path ignores many command return values in init and enable/disable, so transport failures may not propagate. The `max_spi_speed` config field is stored but not visibly applied to `spi->max_speed_hz` in this file. There is no DSI, orientation, or runtime mode selection path.

## Test/build signals
Build should include SPI, MIPI DBI, DRM panel, GPIO, and regulators. Runtime signals include successful DBI SPI initialization, regulator enable/reset sequencing, the 240x320 preferred DPI mode with expected bus flags, command writes during init, and clean display-off/power-off on removal.
