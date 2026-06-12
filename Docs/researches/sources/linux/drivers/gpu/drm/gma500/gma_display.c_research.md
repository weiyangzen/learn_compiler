# Research: sources/linux/drivers/gpu/drm/gma500/gma_display.c

## Purpose
This file implements common GMA500 display helpers for pipe type queries, scanout base programming, palette/gamma loading, CRTC DPMS, cursor handling, page flips, CRTC save/restore, encoder/connector helpers, and generic PLL search.

## Important APIs/Data Structures
Exports include `gma_pipe_has_type()`, `gma_wait_for_vblank()`, `gma_pipe_set_base()`, `gma_crtc_load_lut()`, `gma_crtc_dpms()`, `gma_crtc_prepare()`, `gma_crtc_commit()`, `gma_crtc_disable()`, `gma_crtc_destroy()`, `gma_crtc_page_flip()`, `gma_crtc_funcs`, `gma_crtc_save()`, `gma_crtc_restore()`, `gma_encoder_prepare()`, `gma_encoder_commit()`, `gma_encoder_destroy()`, `gma_best_encoder()`, `gma_connector_attach_encoder()`, `gma_pll_is_valid()`, and `gma_find_best_pll()`.

## Control Flow
Base programming powers the device, pins the framebuffer GEM object, computes offset from x/y/pitch, programs stride/pixel format/base/surface registers, and unpins the previous framebuffer. CRTC DPMS enables or disables DPLL, plane, pipe, vblank, LUT, self-refresh/watermarks, and FIFO arbitration depending on the target mode. Cursor set validates 64x64 ARGB buffers, pins/copies as needed, writes cursor registers, and unpins old cursor objects. Page flip swaps the primary FB, optionally arms a vblank event, calls mode-set-base, and rolls back on failure. PLL search iterates limits looking for the closest dot clock.

## Dependencies
Depends on DRM CRTC/helpers/vblank, GEM pinning, psb IRQ vblank hooks, power wrappers, register maps in `dev_priv->regmap`, chipset ops for Cedarview self-refresh/watermarks, and psb register definitions.

## Integration Points
CRTC initialization outside this subset installs `gma_crtc_funcs` and chipset helper funcs. Cedarview output code uses `gma_encoder_prepare/commit`, `gma_best_encoder`, and `gma_connector_attach_encoder`. Cedarview clock code delegates generic PLL searches to `gma_find_best_pll()`.

## Risks
`gma_wait_for_vblank()` is a fixed 20 ms delay rather than hardware vblank wait. Error handling in `gma_pipe_set_base()` can leave a newly pinned object pinned if an unsupported depth is detected after pinning. Cursor paths differ by `cursor_needs_phys`, requiring preallocated cursor memory for some chips. The palette fallback writes `regs.pipe[0]` regardless of pipe, noted by an in-code FIXME.

## Test/Build Signals
Test scanout for 8/15/16/32 bpp formats, page flips with and without events, cursor set/move/disable, DPMS cycles, vblank enable/disable, CRTC save/restore over suspend, and PLL search against Cedarview limits.
