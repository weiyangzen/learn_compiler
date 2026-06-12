# Research: sources/linux/drivers/gpu/drm/arm/hdlcd_crtc.c

## Purpose
Implements the CRTC and primary plane for the ARM HDLCD DRM driver. The file programs timing registers, pixel format extraction, scanout base/pitch, vblank handling, and atomic CRTC/plane callbacks for a simple RGB scanout engine.

## Important APIs/Data Structures
- `hdlcd_setup_crtc()` creates the primary plane and initializes `hdlcd->crtc`.
- `supported_formats[]` maps DRM FourCCs to `struct pixel_format` bit layouts.
- `hdlcd_set_pxl_fmt()` writes bytes-per-pixel and RGB component select registers.
- `hdlcd_crtc_helper_funcs` supplies mode validation and atomic enable/disable/begin.
- `hdlcd_plane_helper_funcs` validates the single primary plane and updates framebuffer registers.

## Control Flow
Plane initialization builds a FourCC array from `supported_formats[]`, allocates a primary universal plane, and adds helper callbacks. CRTC setup binds that plane to the CRTC. During atomic enable, the pixel clock is prepared, mode timing registers are programmed, the controller command bit is set, and vblank is enabled. During atomic disable, vblank is stopped, the controller is disabled, and the clock is unprepared. Plane updates compute the GEM DMA scanout address and write line length, pitch, line count, and framebuffer base registers.

## Dependencies
- DRM atomic, CRTC, vblank, framebuffer, and GEM DMA helper APIs.
- Linux clock API for `pxlclk` rate validation and enable/disable.
- HDLCD register definitions from `hdlcd_regs.h` and private accessors from `hdlcd_drv.h`.
- `video/pixel_format.h` and `video/videomode.h` for pixel layout and timing conversion.

## Integration Points
- Called from `hdlcd_load()` in `hdlcd_drv.c`.
- Uses `crtc_to_hdlcd_priv()` and `drm_to_hdlcd_priv()` to reach MMIO and clock state.
- Plane checks rely on DRM core CRTC state iteration and `drm_atomic_helper_check_plane_state()`.
- Vblank events are armed or sent from `hdlcd_crtc_atomic_begin()`.

## Risks
- `hdlcd_set_pxl_fmt()` returns success after `WARN_ON(!format)`, so unsupported formats should be filtered before scanout reaches this point.
- Plane disable is rejected while the CRTC is active; callers must disable the CRTC before removing the primary plane.
- Mode clock validation uses a 0.1 percent tolerance; platforms with stricter sinks or inaccurate clock rounding may fail modes.
- Register values subtract one from porch and sync lengths, so zero-length timings would underflow.

## Test/Build Signals
- Build signal is successful compilation with `CONFIG_DRM_HDLCD`.
- Runtime signals include accepted modes from `mode_valid`, correct vblank delivery, visible scanout, and debug logs for invalid source height.
- Format coverage should include all entries in `supported_formats[]`, especially byte-order and 10-bit RGB cases.
