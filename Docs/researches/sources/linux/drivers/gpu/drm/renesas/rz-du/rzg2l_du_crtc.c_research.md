# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_crtc.c

## Purpose
This file implements the single-channel RZ/G2L DU CRTC. It programs display timings, manages DU clocks and reset, coordinates VSP enable/flush, tracks page-flip events, and provides DRM CRTC atomic hooks.

## Important APIs and Data Structures
The exported functions are `rzg2l_du_crtc_create()` and `rzg2l_du_crtc_finish_page_flip()`. Important private helpers include `rzg2l_du_crtc_set_display_timing()`, `rzg2l_du_crtc_get()`, `rzg2l_du_crtc_put()`, and atomic enable/disable/flush callbacks. Register macros define the DU timing, mode control, and pre-buffer control fields.

## Control Flow
CRTC creation obtains reset and `aclk`, `pclk`, and `vclk`, initializes flip wait state, gets the primary VSP plane, and registers a DRM CRTC. Atomic enable powers clocks, deasserts reset, programs timings, enables VSP, enables vblank, and starts output. Atomic flush transfers pending events to driver state and flushes VSP. VSP completion later calls `rzg2l_du_crtc_finish_page_flip()`. Atomic disable waits for pending flips, disables vblank and VSP, stops output, powers down clocks/reset, and sends any disable event.

## Dependencies
It depends on DRM atomic/vblank helpers, clock and reset frameworks, local driver, encoder, KMS, and VSP interfaces, and VSP1 completion callbacks via the VSP file.

## Integration Points
KMS initialization calls `rzg2l_du_crtc_create()`. VSP completion calls page-flip completion. Encoder routing determines which connector feeds the CRTC, while the CRTC writes DU timing registers into the shared MMIO region.

## Risks
Clock enable/disable ordering is important because `dclk` is enabled inside timing setup and disabled in CRTC put. Page-flip timeout fallback completes events after 50 ms to avoid userspace hangs. Atomic flush warns if called while disabled, so sequencing errors are visible.

## Test and Build Signals
Runtime signals include successful mode set, correct display timings, vblank events, page-flip completion under VSP callbacks, and clean disable with no vblank wait timeouts. Build requires the RZ/G2L DU object set and VSP support.
