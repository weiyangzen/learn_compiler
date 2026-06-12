# Research: sources/linux/drivers/video/fbdev/via/global.c

## Purpose
`global.c` defines the VIA framebuffer driver's cross-file global configuration and state variables. These globals describe default display layout, enabled devices, refresh rates, LCD/DVI parameters, hotplug fallback mode, primary device selection, and shared fbdev/private pointers.

## Important APIs/data structures
The file defines integer globals such as `viafb_platform_epia_dvi`, `viafb_device_lcd_dualedge`, `viafb_bus_width`, `viafb_display_hardware_layout`, `viafb_DeviceStatus`, `viafb_refresh`, `viafb_lcd_dsp_method`, `viafb_CRT_ON`, `viafb_DVI_ON`, `viafb_LCD_ON`, `viafb_SAMM_ON`, `viafb_dual_fb`, hotplug mode fields, `viafb_primary_dev`, and `viafb_lcd_panel_id`.

It also defines global pointers `viafbinfo`, `viafbinfo1`, `viaparinfo`, and `viaparinfo1` used across the composite VIA driver.

## Control flow
There is no executable control flow. The file supplies storage and initial values for `extern` declarations in `global.h`.

## Dependencies
It depends on `global.h` for constants such as `STATE_OFF`, `HW_LAYOUT_LCD_DVI`, `CRT_Device`, `LCD_EXPANDSION`, `LCD_OPENLDI`, `None_Device`, and `LCD_PANEL_ID_MAXIMUM`, plus the declarations of `struct fb_info` and `struct viafb_par`.

## Integration points
These globals are read and written by VIA probe, mode setting, DVI, LCD, hotplug, ioctl, and acceleration code. `hw.c` uses them to choose IGA paths, active devices, refresh rates, and saved hotplug mode; `dvi.c` uses platform and bus-width flags for transmitter setup.

## Risks
The design relies on mutable global state, which makes dual-head, hotplug, and mode-setting flows order-sensitive. Defaults such as CRT on, LCD/DVI off, 640x480x32 hotplug mode, and LCD+DVI layout influence behavior before hardware detection completes. Any future concurrency or multi-device support would need to isolate this state per device.

## Test/build signals
Build signals are successful resolution of externs declared in `global.h`. Runtime signals include correct defaults during probe, coherent mode setting after command-line or ioctl changes, and no null dereferences of `viafbinfo`/`viaparinfo` before initialization.
