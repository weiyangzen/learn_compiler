# Research: sources/linux/include/video/samsung_fimd.h

## Purpose
This header is the register-definition layer for Samsung S3C/S5P/Exynos FIMD framebuffer/display controller blocks. It names display control, timing, window, buffer, interrupt, color-key, palette, dithering, blending, and newer FIMD v8 register offsets and field encodings.

## Important APIs/Data Structures
There are no structs or functions; macros are the API. Important groups include `VIDCON*` for global display/output/clock control, `VIDTCON*` for timing, `WINCON(_win)` and `WINCONx_*`/`WINCON0_*`/`WINCON1_*` for per-window formats and blending, `VIDOSD*` for window position and alpha, `VIDW_BUF_*` for DMA addresses and sizes, `VIDINTCON*` for interrupt configuration/status, `WKEYCON`/`WxKEYCON*` for color keying, `WPALCON` for palettes, `BLENDEQx`/`BLENDCON` for blending, and `FIMD_V8_*` for version-specific offsets.

## Control Flow
A FIMD driver programs clocks and output type through `VIDCON0/1/2`, writes vertical and horizontal timings through `VIDTCON0/1/2`, configures each window's format/position/buffer/palette, then enables DMA channels and display output. Interrupt flow uses `VIDINTCON0` to select frame/FIFO/I80 events and reads/clears `VIDINTCON1` status.

## Dependencies
The header is standalone macro data under SPDX GPL-2.0-only. It depends on the Samsung FIMD register ABI and on including driver code to provide I/O accessors and SoC variant knowledge.

## Integration Points
It integrates with Samsung fbdev/DRM display drivers, platform display timing code, panel bridge/DSI/HDMI output selection, DMA buffer setup, and interrupt handlers. Window macros are central to multi-plane overlay composition.

## Risks
Many fields have narrow limits and extended high-bit helpers; failing to mask or include the extended bit macros truncates large coordinates or pitches. Window formats differ between window 0 and later windows, and some modes are explicitly unsupported for specific windows. Version-specific offsets such as FIMD v8 must not be applied to older blocks.

## Test/Build Signals
Build signals are successful compilation of display drivers using these symbols. Runtime signals include correct panel timings, working multi-window scanout, expected alpha/color-key blending, clean frame interrupt delivery, and no FIFO underruns with the programmed buffer pitch and burst length.
