# Research: sources/linux/drivers/video/fbdev/i810/i810_main.h

## Purpose

This header defines the shared internal interface between the i810 main driver, timing implementation, acceleration implementation, and optional I2C/DDC support. It also provides small configuration-dependent helpers.

## Important APIs/Data Structures

- Timing API: `round_off_xres`, `round_off_yres`, `i810_get_watermark`, `i810fb_encode_registers`, and `i810fb_fill_var_timings`.
- Acceleration API: `i810fb_fillrect`, `i810fb_copyarea`, `i810fb_imageblit`, `i810fb_sync`, `i810fb_init_ringbuffer`, and `i810fb_load_front`.
- Optional I2C API: `i810_probe_i2c_connector`, `i810_create_i2c_busses`, and `i810_delete_i2c_busses`, with inline stubs when I2C support is disabled.
- `flush_cache()` is an x86 `wbinvd` helper and a no-op elsewhere.
- `IS_DVT` selects discrete-video-timing behavior when `CONFIG_FB_I810_GTF` is not enabled.

## Control Flow

This file has no runtime control flow beyond inline helpers and preprocessor selection. The key behavior is compile-time symbol routing: the main driver calls a stable timing interface, while the build chooses either the GTF implementation or the DVT implementation. Optional I2C calls collapse to harmless no-ops when EDID support is not compiled in.

## Dependencies

The declarations depend on `struct fb_info`, `struct fb_var_screeninfo`, `struct fb_fillrect`, `struct fb_copyarea`, `struct fb_image`, and `struct i810fb_par` being visible through the included i810 private headers and kernel fbdev headers.

## Integration Points

`i810_main.c` consumes all timing, acceleration, and I2C declarations. `i810_accel.c`, `i810_dvt.c`, and `i810_gtf.c` provide the non-inline definitions. The header is the contract that keeps those source files interchangeable without changing the main fbdev driver.

## Risks

Because the header declares identical timing symbols for two implementations, build configuration must ensure only one provider is linked. `flush_cache()` uses a heavyweight global cache flush on x86; callers assume it is safe before enabling/disabling the ring. The I2C stubs return failure (`1`), so callers must treat nonzero as "no EDID" rather than a fatal condition.

## Test/Build Signals

Build signals are mostly link-level: no duplicate timing symbols, no missing I2C symbols with `CONFIG_FB_I810_I2C` disabled, and successful compilation on x86 and non-x86. Runtime signals include correct DVT/GTF behavior under the selected configuration and graceful operation without EDID support.
