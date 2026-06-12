# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/shmob_drm_plane.c

## Purpose
This file implements SH Mobile DRM primary and overlay planes on top of the DRM atomic plane helpers. It translates checked DRM plane state into LCDC register programming, including framebuffer DMA base addresses, pixel formats, pitch, overlay size/position, alpha, and banked register update triggers.

## Important APIs/data structures
`struct shmob_drm_plane` wraps `struct drm_plane` with an LCDC plane index. `struct shmob_drm_plane_state` extends `struct drm_plane_state` with cached `shmob_drm_format_info` and up to two DMA addresses for planar/semi-planar formats. The public entry point is `shmob_drm_plane_create()`, which allocates a universal plane, registers the supported DRM fourcc list, and attaches primary or overlay helper callbacks. The key helper callbacks are `shmob_drm_plane_atomic_check()`, `shmob_drm_plane_atomic_update()`, and `shmob_drm_plane_atomic_disable()`.

## Control flow
Atomic check obtains the new plane state, clears visibility/format for disabled or invisible planes, runs `drm_atomic_helper_check_plane_state()` with no scaling allowed, validates the format through `shmob_drm_format_info()`, then calls `shmob_drm_plane_compute_base()` to calculate DMA addresses from GEM DMA objects, framebuffer offsets/pitches, and source coordinates. Atomic update dispatches to primary or overlay setup. Primary setup writes `LDDFR`, `LDMLSR`, `LDDDSR`, mirrored source addresses, and toggles `LDRCNTR_MRS`. Overlay setup clears pending plane update state, writes format/geometry/pitch/address registers, then commits update/enable bits in `LDBCR`. Overlay disable clears the overlay format enable and commits the disable.

## Dependencies
The file depends on DRM atomic helpers, GEM DMA framebuffer helpers, local format metadata from the SH Mobile KMS/driver headers, and LCDC register accessors/macros from `shmob_drm_regs.h`. It assumes framebuffer GEM objects are DMA-backed and that YUV formats use plane 1 for chroma data.

## Integration points
CRTC/KMS setup calls `shmob_drm_plane_create()` to instantiate primary and overlay planes. The primary helper exposes `drm_fb_dma_get_scanout_buffer`, tying scanout buffer discovery into DRM fb DMA helpers. Register writes integrate directly with the SH Mobile LCDC MMIO block through `lcdc_write()`, `lcdc_write_mirror()`, and `lcdc_read()`.

## Risks
Scaling is intentionally rejected; callers expecting hardware scaling will fail atomic check. YUV color space handling is hardcoded to REC709 in primary setup, and overlay ROP3 is marked unsupported. DMA address computation is sensitive to format metadata, source coordinate alignment, framebuffer pitches, and plane count. Overlay register updates rely on correct `index` values and LCDC bank behavior.

## Test/build signals
Build coverage comes from compiling the SH Mobile DRM driver with this file included. Runtime signals include successful atomic commits for all listed formats, correct primary scanout, overlay enable/disable transitions, no `unsupported format` debug messages for advertised formats, and absence of visible address/pitch corruption in RGB and NV12/NV16/NV24-style buffers.
