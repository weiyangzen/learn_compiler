# Research: sources/linux/drivers/gpu/drm/panel/panel-ilitek-ili9881c.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for panels built around the Ilitek ILI9881C controller. It supports multiple compatible panels through descriptor data: each variant provides an initialization instruction table, a single fixed display mode, MIPI DSI mode flags, lane count, and a default DCS address mode.

The driver is centered on standard `drm_panel` lifecycle callbacks and a DSI driver registration. It powers the panel, toggles reset, sends vendor page-switch/register commands, exits sleep, turns the display on, and exposes the fixed mode and panel orientation to the DRM connector.

## Important APIs and Data Structures

- `enum ili9881c_op` distinguishes page switches from command/data writes in vendor init tables.
- `struct ili9881c_instr` stores either an `ILI9881C_SWITCH_PAGE` page id or an `ILI9881C_COMMAND` command/data pair.
- `struct ili9881c_desc` is the per-compatible descriptor: init table, mode pointer, mode flags, default address mode, and DSI lane count.
- `struct ili9881c` is runtime state: `drm_panel`, `mipi_dsi_device`, descriptor pointer, `power` regulator, `reset` GPIO, orientation, and current address mode.
- `ILI9881C_SWITCH_PAGE_INSTR()` and `ILI9881C_COMMAND_INSTR()` compact the large static init tables.
- `ili9881c_switch_page()` writes the vendor page-select sequence using DSI generic write.
- `ili9881c_send_cmd_data()` writes one vendor command/data byte pair.
- `ili9881c_prepare()` and `ili9881c_unprepare()` implement the power/reset/init and sleep/power-off paths.
- `ili9881c_get_modes()` duplicates the descriptor mode, fills connector physical size from the mode, sets bus format to RGB888, and marks the mode preferred.
- `ili9881c_get_orientation()` returns the orientation parsed from device tree.

The file contains init sequences and mode descriptors for panels such as `bananapi,lhr050h41`, `feixin,k101-im2byl02`, `kedei,kd050hdfia020`, `powkiddy,rgb10max3-panel`, Raspberry Pi 5-inch and 7-inch panels, and others.

## Control Flow

Probe allocates `struct ili9881c` with `devm_drm_panel_alloc()`, retrieves the OF match descriptor, gets the `power` regulator and `reset` GPIO, reads panel orientation, sets up optional backlight, registers the DRM panel, configures DSI lanes/format/mode flags, and attaches to the DSI host.

Prepare enables the power regulator, performs reset timing, switches through every descriptor init instruction, sends `MIPI_DCS_SET_ADDRESS_MODE` using the descriptor default, exits sleep mode, waits, and sets display on. The init loop accumulates DSI errors through `struct mipi_dsi_multi_context`; a failure after command emission disables the regulator and returns the accumulated error.

Unprepare sends display-off and enter-sleep commands, waits for sleep entry, asserts reset, and disables the regulator. Remove detaches from the DSI host and removes the DRM panel.

## Dependencies

The driver depends on Linux regulator and GPIO consumer APIs, OF match data, DRM panel helpers, MIPI DSI helpers, DRM mode helpers, and DCS command definitions from `video/mipi_display.h`. It assumes a MIPI DSI host that can transmit vendor generic writes and DCS commands in low-power mode.

## Integration Points

- Device tree compatible strings select `struct ili9881c_desc` entries in `ili9881c_of_match`.
- The device tree must provide a `power` regulator and `reset` GPIO; optional backlight and `rotation`/orientation properties are integrated through DRM helpers.
- The DSI host consumes `dsi->lanes`, `dsi->format = MIPI_DSI_FMT_RGB888`, and descriptor `mode_flags`.
- DRM connector probing calls `get_modes()` to obtain the fixed mode and display metadata.

## Risks

The biggest risk is the size and opacity of the vendor register tables. A single incorrect byte, page switch, or delay can produce blank panels, bad gamma, wrong scan direction, or power sequencing stress. The descriptor model also reuses common power timing across many panels even though panels may have different electrical requirements.

`ili9881c_prepare()` has several early regulator-enable error paths and a command-accumulation path; changes should preserve cleanup on all failures. Orientation and address-mode interaction is another sensitive area because the descriptor sets DCS address mode while device tree orientation is separately reported to DRM.

## Test and Build Signals

Useful build signal is compiling this file with the DRM panel and MIPI DSI configuration that enables the module. Static checks should focus on descriptor completeness, `ARRAY_SIZE()` init lengths, and error cleanup in probe/prepare.

Runtime signals are DSI attach success, regulator/GPIO acquisition success, `get_modes()` exposing exactly one preferred mode for the matched panel, clean suspend/resume or unprepare/prepare cycles, and absence of DSI transfer errors during the vendor init sequence. Hardware validation should check power sequencing, orientation, backlight timing, color/gamma, and display-on after repeated resets.
