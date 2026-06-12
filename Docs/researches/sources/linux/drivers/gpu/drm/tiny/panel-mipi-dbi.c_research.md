# Research: sources/linux/drivers/gpu/drm/tiny/panel-mipi-dbi.c

## Purpose
`panel-mipi-dbi.c` is a generic DRM SPI panel driver for MIPI DBI-compatible display controllers. Instead of hard-coding a controller init table in C, it reads panel timing from device tree and a binary firmware command stream derived from the compatible string.

## Important APIs/Data Structures
`struct panel_mipi_dbi_format` maps DT format names to DRM fourcc and bpp. `struct panel_mipi_dbi_config` describes the firmware header and packed command stream, while `struct panel_mipi_dbi_commands` stores the validated copy. `struct panel_mipi_dbi_device` embeds `mipi_dbi_dev` and KMS objects. The driver uses MIPI DBI helpers, DMA GEM vmap, regulators, backlight, firmware loading, OF panel timing, and DRM client setup with a bpp-specific preferred fourcc.

## Control Flow
Probe reads panel timing via `of_get_drm_panel_display_mode()`, validates that only usable back-porch offsets and dimensions are present, gets `power` and `io` regulators, backlight, optional reset and nonexclusive dc GPIO, initializes SPI DBI, optionally marks the bus write-only, loads `<compatible>.bin`, validates the firmware magic/version/command bounds, selects pixel format, initializes the DBI device with a computed transmit buffer size, creates KMS objects, registers DRM, and starts a client. Atomic enable powers on and conditionally resets; when a reset happens, it executes the firmware command stream and then enables backlight.

## Dependencies
The driver depends on device tree panel timing, firmware availability, SPI, regulators named `power` and `io`, optional GPIOs, backlight, DRM MIPI DBI helpers, and MIPI DCS for the NOP/delay convention.

## Integration Points
The generic compatible is `panel-mipi-dbi-spi`, but the firmware filename uses the first DT `compatible` string plus `.bin`. Supported DT `format` values are `r5g6b5` and `b6x2g6x2r6x2`; older DTs default to RGB565.

## Risks
Missing or malformed firmware fails probe. The command stream format has only byte-sized parameter lengths and encodes delays as `NOP,1,<ms>`, so authoring errors can silently affect hardware behavior after validation passes. Timing validation rejects many normal display timings because this driver only uses dimensions and offsets.

## Test/Build Signals
Good signals include successful firmware request and validation logs, fixed mode enumeration from DT timing, correct color format client setup, visible panel init after reset, and suspend/resume through DRM mode-config helpers.
