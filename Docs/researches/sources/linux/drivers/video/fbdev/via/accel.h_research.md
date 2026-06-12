# Research: sources/linux/drivers/video/fbdev/via/accel.h

## Purpose
`accel.h` defines VIA Unichrome 2D engine, MMIO, hardware cursor, virtual queue, command, status, and bitblt constants used by `accel.c` and the broader VIA framebuffer driver.

## Important APIs/data structures
The header defines `FB_ACCEL_VIA_UNICHROME`, VGA MMIO base offsets, cursor and virtual queue sizes, MMIO blit aperture offsets, H2/H5 and M1 engine register offsets, bpp mode bits, command bits, pitch enable, busy masks, `MAXLOOP`, and operation identifiers `VIA_BITBLT_COLOR`, `VIA_BITBLT_MONO`, and `VIA_BITBLT_FILL`.

Its public function prototypes are `viafb_setup_engine()`, `viafb_reset_engine()`, `viafb_show_hw_cursor()`, and `viafb_wait_engine_idle()`.

## Control flow
This header has no runtime control flow. Its constants are combined by `accel.c` to construct register writes, validate engine states, poll busy bits, and reserve fixed-size framebuffer areas for cursor and queue storage.

## Dependencies
The prototypes depend on `struct fb_info` and `struct viafb_par` declarations provided indirectly by VIA driver headers. The register offsets match VIA 2D hardware generations and must stay synchronized with chip selection in `chip.h` and `accel.c`.

## Integration points
`global.h` includes this header, making acceleration constants and prototypes available throughout the VIA fbdev composite driver. Higher-level drawing and modesetting code can call the exported helpers without knowing the specific 2D engine register layout.

## Risks
Constants encode hardware ABI; incorrect values can hang the engine or corrupt framebuffer memory. `CURSOR_SIZE` and `VQ_SIZE` are fixed reservations that reduce available framebuffer memory. Busy masks differ across H2/H5/M1 generations, so using the wrong mask can either spin unnecessarily or report idle too early.

## Test/build signals
Build signals are compile-time use by `accel.c` with no duplicate definitions. Runtime signals are indirect: correct engine reset, bitblt, cursor visibility, and idle polling on each supported VIA 2D engine generation.
