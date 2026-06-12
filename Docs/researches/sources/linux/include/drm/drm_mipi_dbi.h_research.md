# Research: sources/linux/include/drm/drm_mipi_dbi.h

## Purpose
`drm_mipi_dbi.h` declares helper support for MIPI DBI LCD controllers, especially small SPI-attached panels using DRM simple display pipelines. It combines bus command helpers with default KMS plane, CRTC, connector, mode-config, and debugfs helper macros.

## Important APIs/Data Structures
- `struct mipi_dbi` stores command locking, bus command callback, read-command whitelist, byte swapping, reset GPIO, SPI device, D/C GPIO, write-memory bits-per-word, and 9-bit transmit buffer state.
- `struct mipi_dbi_dev` embeds `struct drm_device`, fixed mode, native pixel format, transfer buffer, rotation/offsets, optional backlight and regulators, the DBI interface, and driver private pointer.
- Initialization and power helpers include `mipi_dbi_spi_init()`, `drm_mipi_dbi_dev_init()`, `mipi_dbi_hw_reset()`, `mipi_dbi_poweron_reset()`, and `mipi_dbi_poweron_conditional_reset()`.
- Command/data helpers include `mipi_dbi_command_read()`, `mipi_dbi_command_buf()`, `mipi_dbi_command_stackbuf()`, `mipi_dbi_command()`, `mipi_dbi_buf_copy()`, and SPI transfer speed helpers.
- KMS helper macros define standard plane formats, plane funcs/helper funcs, CRTC funcs/helper funcs, connector funcs/helper funcs, and mode config funcs/helper funcs.

## Control Flow
A driver initializes the SPI DBI bus, initializes the embedded DRM device with a fixed mode and pixel format, and then uses the provided helper func macros to wire a small atomic KMS pipeline. Atomic plane updates copy framebuffer clips into `tx_buf`, optionally swap bytes, and send DBI memory-write commands. Power-on paths reset hardware and check display state. Debugfs support is present only when `CONFIG_DEBUG_FS` is enabled.

## Dependencies
The header includes Linux mutex support and DRM atomic state, DRM device, GEM atomic, GEM framebuffer, and probe helper headers. It forward-declares GPIO, regulator, SPI, iosys map, rect, and format conversion types.

## Integration Points
It integrates with SPI, GPIO reset/D-C lines, regulators, backlight, GEM shadow plane helpers, atomic helper commit, probe helpers, framebuffer dirty creation, and optional DRM debugfs minor initialization.

## Risks
`mipi_dbi_command()` assumes `dbi->spi` is valid for error reporting. Transfer buffers must be sized for clipped updates, and byte swapping must match panel pixel format. Power/reset sequencing is device-specific despite common helpers. The fixed-mode model is a poor fit for dynamic-display panels. Debugfs hooks are compiled away without `CONFIG_DEBUG_FS`.

## Test/Build Signals
Build requires SPI/GPIO/regulator/backlight declarations through including translation units and DRM helper headers. Tests or driver probes should validate SPI init paths, command read/write failure reporting, reset/power sequencing, RGB565/XRGB8888 buffer conversion, atomic plane update clipping, mode validation against fixed mode, and debugfs compilation with and without `CONFIG_DEBUG_FS`.
