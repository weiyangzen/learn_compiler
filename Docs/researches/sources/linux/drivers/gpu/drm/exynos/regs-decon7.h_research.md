# Research: sources/linux/drivers/gpu/drm/exynos/regs-decon7.h

## Purpose
`regs-decon7.h` defines register offsets and bitfields for a newer Exynos DECON7 display controller layout, covering global control, output interface selection, windows, OSD geometry, buffer addresses, interrupts, blending, color keying, and timing registers.

## Important APIs and Data Structures
- The header exports macros only.
- Register offsets include `VIDCON0`, `VIDOUTCON0`, `WINCON(_win)`, buffer-address helpers, `VIDOSD_*`, `WKEYCON*`, `BLENDE(_win)`, `VIDINTCON*`, and timing registers.
- Field macros pack window formats, burst settings, alpha selection, OSD top-left/bottom-right coordinates, color-key values, blend coefficients, interrupt masks, and timing porch/sync values.

## Control Flow
No code executes in this file. DECON7 driver logic uses these macros to configure controller state during probe, mode setting, plane updates, interrupt handling, and shutdown.

## Dependencies
The header depends on the including driver to provide normal kernel integer types and bit operation context. It should be included only by code targeting the DECON7 register map because some symbol names overlap with older DECON headers.

## Integration Points
The file bridges DRM plane/CRTC state to DECON7 MMIO programming. Window macros map naturally to Exynos plane concepts such as pixel format, alpha, framebuffer base, pitch/offset, and destination rectangle. Interrupt macros integrate with vblank/frame event handling.

## Risks
The file contains a likely typo-style macro `VIDW_BLKSIZE(win)` that uses `_win` in its body; callers must avoid or fix it. Many field constructors assume caller-side range validation. Shared names such as `VIDCON0` and `SHADOWCON` can collide if multiple DECON register headers are included together.

## Test and Build Signals
Compile DECON7 users with warnings enabled to catch macro issues. Runtime validation should cover window format programming, interrupt enable/clear behavior, RGB/I80 output selection, blending coefficients, color-key control, and timing register values on matching hardware.
