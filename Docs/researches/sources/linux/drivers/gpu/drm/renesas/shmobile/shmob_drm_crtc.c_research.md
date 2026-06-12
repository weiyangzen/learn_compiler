# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/shmob_drm_crtc.c

## Purpose
This file implements SH-Mobile LCDC CRTC, encoder, and connector support. It programs LCDC timing and bus-format registers, manages page-flip events and vblank, creates primary and overlay planes, and supports both OF bridge connectors and legacy platform-data panels.

## Important APIs and Data Structures
Public functions are `shmob_drm_crtc_create()`, `shmob_drm_crtc_finish_page_flip()`, `shmob_drm_encoder_create()`, and `shmob_drm_connector_create()`. Important private data includes the `shmob_drm_bus_fmts` mapping, CRTC helper functions, legacy connector helpers, and the local `to_shmob_crtc()` and `to_shmob_connector()` conversions.

## Control Flow
CRTC creation creates one primary plane and four overlays, initializes the CRTC, adds atomic helpers, and starts with vblank off. Atomic enable resumes runtime PM, resets/enables LCDC, stops output, disables interrupts, configures clocks, programs geometry and bus format, enables display output, starts LCDC, and enables vblank. Disable waits for pending flips, turns vblank off, stops LCDC, disables output, and drops runtime PM. Legacy page flip stores a pending event and updates the primary plane framebuffer. Connector creation either builds a platform-data connector with a fixed videomode or creates a bridge connector.

## Dependencies
It depends on DRM atomic/vblank/bridge/panel/simple-encoder helpers, runtime PM, OF graph, videomode conversion, local plane creation, and LCDC register helpers/macros.

## Integration Points
The driver IRQ handler calls `shmob_drm_crtc_finish_page_flip()`. KMS initialization calls CRTC, encoder, and connector creation. Plane code supplies scanout programming, and connector display info supplies bus format and flags used by CRTC geometry setup.

## Risks
The CRTC directly busy-waits for LCDC power state changes with `cpu_relax()`. Interrupt enable and status share `LDINTR`, requiring locking in both CRTC and IRQ paths. Legacy page flipping is custom and may diverge from full atomic plane-update expectations. Unsupported bus formats fall back to RGB888 with warnings.

## Test and Build Signals
Runtime signals include LCDC reset completion, dot-clock start, vblank IRQ delivery, page-flip completion or timeout, correct bus-format programming, and successful connector creation through both OF bridge and platform-data paths.
