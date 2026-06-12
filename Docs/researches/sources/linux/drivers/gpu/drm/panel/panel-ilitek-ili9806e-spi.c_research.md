# Research: sources/linux/drivers/gpu/drm/panel/panel-ilitek-ili9806e-spi.c

## Purpose
This file implements the SPI-control/DPI-output transport driver for an ILI9806E panel using the shared ILI9806E core. It currently supports the Rocktech RK050HR345-CT106A panel.

## Important APIs/data structures
`struct ili9806e_spi_panel` stores the SPI device, embedded `mipi_dbi`, and matched descriptor. `struct ili9806e_spi_panel_desc` stores the fixed display mode, media bus format, bus flags, and init sequence.

Panel callbacks are `ili9806e_spi_prepare`, `ili9806e_spi_unprepare`, and `ili9806e_spi_get_modes`. Command transport is MIPI DBI over SPI through `mipi_dbi_command`, while power and panel registration come from the ILI9806E core.

## Control flow
Probe allocates transport state, stores the SPI device and match descriptor, initializes MIPI DBI over SPI without a D/C GPIO, then calls `ili9806e_probe` with DPI connector type. Prepare powers on through the core and runs the descriptor init sequence. The Rocktech init switches ILI9806E pages, programs interface, power, timing, gamma, and GIP registers, exits sleep, waits, turns display on, and waits again.

Unprepare sends display-off and sleep-in over DBI, then powers off through the core. Mode reporting duplicates the fixed 480x854 mode, sets physical dimensions, assigns DPI bus flags, and publishes the RGB888 bus format.

## Dependencies
The file depends on SPI, MIPI DBI helpers, DRM panel and display-info APIs, DRM bus flag/media bus format constants, MIPI DCS constants, and the shared ILI9806E core header.

## Integration points
OF compatible `rocktech,rk050hr345-ct106a` and SPI ID `rk050hr345-ct106a` bind this driver. Board data must provide the core-required reset GPIO, `vdd`, optional backlight, and SPI control bus. The display pipeline consumes the registered DPI panel mode plus `MEDIA_BUS_FMT_RGB888_1X24` and DE-high/posedge flags.

## Risks
DBI command return values in init/off are not checked, so SPI failures may not propagate. `ili9806e_spi_unprepare` logs power-off failure but still returns 0. The core currently provisions only `vdd` for this compatible, so additional power rails require core changes. The SPI control path and DPI data path must both be described correctly by board integration.

## Test/build signals
Build should compile and link with SPI, MIPI DBI, DRM panel, media bus format, and ILI9806E core support. Runtime signals include successful `mipi_dbi_spi_init`, core panel registration, the fixed 480x854 preferred mode with RGB888 bus format, visible display after init/display-on, and clean off/sleep/reset/regulator shutdown.
