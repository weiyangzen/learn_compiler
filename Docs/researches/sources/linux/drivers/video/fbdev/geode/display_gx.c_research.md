# Research: sources/linux/drivers/video/fbdev/geode/display_gx.c

## Purpose
`display_gx.c` implements display-controller support for AMD Geode GX framebuffer devices. It determines framebuffer memory size, computes line stride, programs the GX display controller for a selected fbdev mode, and writes hardware palette entries.

## Important APIs/Data Structures
Public functions are `gx_frame_buffer_size()`, `gx_line_delta(int xres, int bpp)`, `gx_set_mode(struct fb_info *info)`, and `gx_set_hw_palette_reg()`.

The functions operate on `struct gxfb_par` from `gxfb.h`, using helper accessors such as `read_dc()`, `write_dc()`, `gx_set_dclk_frequency()`, and `gx_configure_display()`.

## Control Flow
`gx_frame_buffer_size()` reads framebuffer size either from GLIU MSRs when VSA2 is absent or from VSA II virtual registers when present. `gx_line_delta()` rounds the byte stride up to an 8-byte boundary.

`gx_set_mode()` unlocks display-controller registers, disables timing and FIFO/compression, programs the display clock, clears and rebuilds general/display configuration, sets framebuffer start, pitch, line size, pixel format, horizontal and vertical timings, writes final configuration, calls the video-output configuration hook, and relocks the controller.

`gx_set_hw_palette_reg()` converts 16-bit fbdev color inputs to hardware RGB888 and writes palette address/data registers.

## Dependencies
The file depends on Geode GX-specific headers and helpers from `gxfb.h`, CS5535/VSA detection, MSR access, I/O port access, fbdev mode data, and MMIO register definitions supplied outside this listed file.

## Integration Points
The GX core driver links this object into `gxfb.o` and calls its display-controller functions during probe, mode setting, stride calculation, and palette updates. Video-output hooks configure CRT/panel routing after timing registers are set.

## Risks
Clock and timing programming require strict sequencing with delays around FIFO/timing disable. Framebuffer-size detection differs between VSA and non-VSA environments, so incorrect platform detection can expose wrong memory size. Only 8, 16, and 32 bpp are handled in display config.

## Test/Build Signals
Build signals require `CONFIG_FB_GEODE_GX` and the GX core symbols. Runtime validation includes correct detected VRAM size, 8-byte-aligned line length, successful mode changes, visible output at 8/16/32 bpp, and correct palette colors in 8 bpp mode.
