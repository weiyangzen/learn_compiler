# Research: sources/linux/drivers/gpu/drm/panel/panel-innolux-ej030na.c

## Purpose

This file implements a DRM panel driver for the Innolux/Chimei EJ030NA TFT LCD panel. Unlike the DSI panel drivers nearby, this panel is configured over SPI/regmap and exposes a DPI connector mode with parallel RGB bus metadata.

The driver powers the panel, resets it, writes a fixed register initialization sequence, controls standby through a panel register, and advertises 320x480 display modes at 60 Hz and 50 Hz.

## Important APIs and Data Structures

- `struct ej030na_info` stores the mode array, physical dimensions, media bus format, and bus flags.
- `struct ej030na` stores the `drm_panel`, SPI device, regmap, matched panel info, power regulator, and reset GPIO.
- `ej030na_init_sequence` is a `struct reg_sequence` array written through `regmap_multi_reg_write()`.
- `ej030na_regmap_config` defines 8-bit register and value fields with max register `0x5a`.
- `ej030na_prepare()` enables power, pulses reset, and writes the init register sequence.
- `ej030na_enable()` writes standby-off register `0x2b = 0x01` and waits 120 ms if a backlight exists.
- `ej030na_disable()` writes standby-on register `0x2b = 0x00`.
- `ej030na_get_modes()` duplicates all modes from `ej030na_info`, marks the mode preferred only when there is one mode, and sets bpc, physical size, bus format, and bus flags.

## Control Flow

Probe allocates a DRM panel as a DPI connector, initializes SPI regmap, loads OF match data, gets the `power` regulator and mandatory `reset` GPIO, wires optional backlight, and registers the panel.

Prepare enables the regulator, pulses reset high then low, and writes the entire register init sequence through regmap. If the register write fails, the regulator is disabled before returning the error. Enable exits standby; disable re-enters standby. Unprepare asserts reset and disables power. Remove removes the panel, then calls disable and unprepare.

## Dependencies

The driver depends on SPI, regmap, regulator and GPIO consumer APIs, OF match data, DRM panel and mode helpers, and media bus format definitions. It does not use MIPI DSI; the actual pixel data path is DPI/parallel RGB as described by display info bus format and flags.

## Integration Points

- The OF compatible string is `innolux,ej030na`.
- Device tree must provide a `power` regulator and `reset` GPIO; an optional backlight can be referenced through standard DRM panel backlight binding.
- The SPI device provides the command/control path via regmap.
- DRM connector setup consumes `MEDIA_BUS_FMT_RGB888_3X8_DELTA`, positive-edge pixel sampling, data-enable-low flag, 8 bpc, and the 70 mm by 51 mm physical size.

## Risks

The init sequence is a fixed register table with no readback validation. A register-map or bus-format mistake can produce a correctly probed but visually broken panel. Because there are two modes and neither is marked preferred, userspace mode choice may depend on external policy.

Remove calls `drm_panel_remove()` before disable/unprepare, which is a pattern to be aware of if lifecycle behavior is changed. `regmap_write()` return values in enable/disable are ignored, so SPI failures during standby changes are not surfaced to callers.

## Test and Build Signals

Build signal comes from compiling the SPI/regmap DRM panel driver with media bus format support. Static checks should verify the OF match data, regmap bounds, and that all mandatory resources are requested.

Runtime tests should verify SPI regmap initialization, regulator and reset GPIO behavior, both advertised modes, connector bus format/flags, standby register writes, and that enabling the backlight after the 120 ms delay avoids displaying an uninitialized image.
