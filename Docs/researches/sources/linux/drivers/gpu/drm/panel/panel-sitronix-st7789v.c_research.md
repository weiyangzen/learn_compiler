# Research: sources/linux/drivers/gpu/drm/panel/panel-sitronix-st7789v.c

## Purpose
This file implements a SPI-configured DPI DRM panel driver for Sitronix ST7789V LCD controllers and several compatible small panels. It programs controller registers over 9-bit SPI while the pixel stream is provided as a parallel DPI-style interface.

## Important APIs/data structures
`struct st7789v` stores the DRM panel, selected `struct st7789_panel_info`, SPI device, reset GPIO, power regulator, and orientation. `struct st7789_panel_info` carries the fixed mode, bus format, bus flags, invert-mode policy, optional partial-mode bounds, and related panel behavior. Low-level helpers `st7789v_spi_write()`, `st7789v_write_command()`, `st7789v_write_data()`, and `st7789v_read_data()` implement 9-bit command/data transactions and optional ID reads.

## Control flow
Probe allocates the panel, configures 9-bit SPI, resolves match data, gets the `power` regulator and optional reset GPIO, binds a backlight from DT, reads orientation, and adds the panel. `prepare()` validates the bus format, enables power, toggles reset, optionally checks display ID, exits sleep, programs address mode, pixel format, porch, gate, VCOM, power, gamma, inversion, optional partial window, RAM control, and RGB interface control. `enable()` sends display-on. `disable()` sends display-off. `unprepare()` sends sleep-in and disables the regulator.

## Dependencies
The driver depends on SPI, GPIO, regulator, DRM panel/modes, DRM display info, media bus formats, MIPI DCS command definitions, OF/SPI match data, and panel orientation helpers.

## Integration points
The SPI driver exposes compatible strings for the generic ST7789V and specific Inanbo, EDT, and Jasonic panels. DRM connectors receive one preferred mode, physical dimensions, 6 bpc display info, bus flags, bus format, and orientation. Backlight is integrated through `drm_panel_of_backlight()`.

## Risks
The SPI read path reconstructs data from unusual 9-bit transfers and allows probing to continue on unrecognized IDs, so incorrect Rx wiring or DT bus-width description can mask real mismatches. `ST7789V_TEST()` stops on the first failed register write during prepare, but regulator cleanup is not performed on mid-sequence failures. Partial mode assumes userspace uses the advertised mode; different modes can introduce margins. Several timings are reverse engineered, especially `t28cp45tn89_mode`, so hardware validation is more important than static review.

## Test/build signals
Build with SPI and DRM panel support. Runtime signs include successful 9-bit SPI setup, optional ID warning only when expected, successful power/reset sequencing, advertised connector bus format/flags matching board wiring, correct orientation, and visible output after display-on. Exercise panels with and without partial mode and with SPI Rx disabled or enabled.
