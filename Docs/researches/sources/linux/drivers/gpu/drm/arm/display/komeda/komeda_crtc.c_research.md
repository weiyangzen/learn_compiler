# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_crtc.c

## Purpose
This file implements Komeda CRTC behavior: atomic validation, mode preparation/unpreparation, hardware flushes, vblank and flip event handling, mode validation/fixup, CRTC object creation, bridge attachment, and color-management exposure.

## Important APIs/data structures
Exported APIs include `komeda_crtc_get_color_config()`, `komeda_crtc_get_aclk()`, `komeda_crtc_handle_event()`, `komeda_crtc_flush_and_wait_for_flip_done()`, `komeda_kms_setup_crtcs()`, and `komeda_kms_add_crtcs()`. It defines DRM CRTC helper funcs and CRTC funcs for atomic and vblank operations.

## Control flow
Atomic check updates clock ratio on modesets, builds display data flow for active CRTCs, then releases unclaimed master/slave resources. Enable gets runtime PM, changes device opmode, sets/enables clocks, enables vblank, and flushes state. Disable performs one- or two-phase pipeline disable, waits for flip completion, disables vblank/clocks/opmode, and drops runtime PM. Flush commits pipeline updates and writeback jobs, then calls chip flush. Event handling maps VSYNC, EOW, and FLIP events to DRM vblank, writeback completion, pending events, or disable completion.

## Dependencies
It depends on Linux clock, OF, PM runtime, spinlock, DRM atomic/vblank/simple encoder/bridge APIs, and Komeda device/KMS/pipeline helpers.

## Integration points
`komeda_kms.c` calls setup/add CRTC APIs during attach. IRQ handling calls `komeda_crtc_handle_event()`. Generic pipeline state code is invoked during atomic check and pipeline update/disable during flush/disable.

## Risks
Commit completion depends on hardware FLIP events within `HZ`. Dual-link mode halves horizontal timings and pixel clock in mode fixup, so bridge/mode validation must agree. Clock and opmode sequencing is protected by `mdev->lock` and must remain consistent across dual-display transitions.

## Test/build signals
Signals include successful bridge attachment, mode validation for supported clocks, vblank enable/disable operation, atomic modeset and page-flip completion, writeback EOW signaling, and clean two-phase disable.
