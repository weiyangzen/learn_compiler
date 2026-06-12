# Research: sources/linux/drivers/gpu/drm/panel/panel-lg-lg4573.c

## Purpose
This SPI-based DRM panel driver configures LG4573 LCD controller panels that expose a DPI video interface. It writes controller configuration sequences over SPI and advertises a fixed 480x800 mode.

## Important APIs/data structures
`struct lg4573` embeds the DRM panel and stores the SPI device. SPI writes are wrapped by `lg4573_spi_write_u16()`, `lg4573_spi_write_u16_array()`, and `lg4573_spi_write_dcs()`. Controller setup is split into display mode, power, and gamma arrays. `lg4573_drm_funcs` exposes `enable`, `disable`, and `get_modes`.

## Control flow
`lg4573_probe()` allocates a DPI panel, sets `spi->bits_per_word = 8`, runs `spi_setup()`, and adds the panel. `enable()` sends display mode, power, and gamma settings through `lg4573_init()`, then exits sleep and turns display on. `disable()` sends display-off, waits 120 ms, and enters sleep. `get_modes()` duplicates the 480x800 mode and sets physical dimensions.

## Dependencies
The file depends on SPI, DRM panel/mode APIs, MIPI DCS command constants, and timing delays. Included regulator/GPIO headers are not used by the final driver state.

## Integration points
It binds through `compatible = "lg,lg4573"` and registers as an SPI driver named `lg4573`. The DRM connector type is DPI, so an external display controller must provide pixel data while SPI only configures the panel controller.

## Risks
`lg4573_enable()` calls `lg4573_init()` without checking its return before `lg4573_power_on()`, so configuration write failures may be hidden. There is no explicit regulator, reset, or backlight integration in this driver. Remove directly powers off before removing the DRM panel.

## Test/build signals
Signals include successful SPI setup, successful 16-bit command writes, visible 480x800 output over DPI, display-off sleep sequencing on disable/remove, and probe through the OF compatible. Hardware testing should verify whether additional board-level power/reset handling is required outside this driver.
