# Research: sources/linux/include/video/sh_mobile_lcdc.h

## Purpose
This header defines Renesas SH-Mobile LCDC register bits and the platform-data structures used to describe LCDC channels, overlays, system-bus panels, clocks, and backlights.

## Important APIs/Data Structures
Register macros cover clock selection (`_LDDCKR`, `LDDCKR_*`), interrupts/status (`_LDINTR`, `_LDSR`), controller reset/enable registers, interface/timing flags (`LDMT1R_*`), data format flags (`LDDFR_*`), and system bus read/write registers. Enumerations define RGB/SYS/YUV interface types, channel roles, and clock sources. `struct sh_mobile_lcdc_sys_bus_ops` contains panel bus callbacks, `struct sh_mobile_lcdc_panel_cfg` provides panel dimensions and power/transfer hooks, `struct sh_mobile_lcdc_bl_info` describes backlight control, `struct sh_mobile_lcdc_chan_cfg` describes a display channel, and `struct sh_mobile_lcdc_info` aggregates two channels and overlay limits.

## Control Flow
Platform code fills `sh_mobile_lcdc_info`; probe selects a clock source, configures each enabled channel, programs interface type and timing flags, registers backlight/panel callbacks, and configures overlays. For SYS bus panels, the driver calls `setup_sys`, then uses `write_index`, `write_data`, and `start_transfer` to push commands/data. Display power paths call `display_on`, `display_off`, and backlight setters.

## Dependencies
The header includes `<linux/fb.h>` for `struct fb_videomode` and references `struct platform_device` without declaring it locally. It depends on the SH-Mobile LCDC driver and platform devices providing transmitter and panel objects.

## Integration Points
It is a board/platform-data integration header for SH-Mobile LCDC fbdev-style drivers. It connects LCDC channels to LCD panels, HDMI/DSI transmitter devices, system-bus panel command callbacks, overlay capabilities, and backlight control.

## Risks
`interface_type`, `fourcc`, `colorspace`, and `flags` must match panel wiring and pixel format expectations. SYS bus callbacks can be NULL or incorrectly sequenced, producing hung transfers. Clock divider and source selection errors can create invalid pixel clocks. Overlay maxima must reflect hardware limits to prevent buffer overrun or unsupported modes.

## Test/Build Signals
Build signals include successful platform-data compilation with fbdev types visible. Runtime signals include valid mode registration from `lcd_modes`, correct panel bus transfers, visible output on selected channel, working backlight callbacks, and overlay formats being accepted only within declared limits.
