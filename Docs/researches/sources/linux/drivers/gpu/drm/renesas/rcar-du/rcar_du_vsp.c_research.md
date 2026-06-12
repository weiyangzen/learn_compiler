# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_vsp.c

## Purpose
This file implements the R-Car DU compositor path backed by the VSP1 hardware. It creates DRM planes that map to VSP RPF inputs, translates DRM plane state into `vsp1_du_atomic_config`, controls the VSP LIF feeding each CRTC, and bridges VSP completion callbacks to vblank, page-flip, CRC, and writeback completion.

## Important APIs and Data Structures
Exported entry points are `rcar_du_vsp_init()`, `rcar_du_vsp_enable()`, `rcar_du_vsp_disable()`, `rcar_du_vsp_atomic_begin()`, `rcar_du_vsp_atomic_flush()`, `rcar_du_vsp_map_fb()`, and `rcar_du_vsp_unmap_fb()`. Important local objects include `rcar_du_vsp_formats`, `rcar_du_vsp_formats_gen4`, custom plane state allocation, and the `vsp1_du_lif_config` and `vsp1_du_atomic_pipe_config` passed to VSP1.

## Control Flow
Initialization finds the VSP platform device from DT, creates a device link, calls `vsp1_du_init()`, allocates one primary plane per CRTC and overlays for remaining VSP inputs, and attaches DRM plane helpers. Atomic plane check records format metadata; prepare maps framebuffer planes into VSP-visible scatterlists; update emits `vsp1_du_atomic_update()` or disables the input. CRTC enable sets up a DU plane source and VSP LIF. Atomic flush prepares writeback configuration and commits the pipe to VSP. The VSP callback handles vblank, page flips, writeback, and CRC.

## Dependencies
It depends on DRM atomic helpers, DMA GEM helpers, scatter-gather DMA APIs, `media/vsp1.h`, and local DU CRTC/KMS/writeback helpers. Imported dma-bufs use copied sg tables; local GEM DMA objects use `dma_get_sgtable()`.

## Integration Points
R-Car CRTC code calls the enable, disable, begin, and flush functions. Writeback uses the framebuffer map/unmap helpers. KMS format information supplies V4L2 pixel formats for VSP.

## Risks
Framebuffer mapping failure paths must unmap only successfully mapped planes. Imported dma-bufs may be non-contiguous, so sg table copying is essential. Format alpha stripping when pixel blending is disabled must stay aligned with format tables. Device link and `put_device()` cleanup ordering protect suspend/resume and references.

## Test and Build Signals
Build requires `CONFIG_DRM_RCAR_VSP` and VSP1 support. Runtime signals include successful atomic modesets with primary and overlay planes, page-flip completion, CRC capture, writeback completion, dma-buf import scanout, and suspend/resume ordering with the VSP supplier.
