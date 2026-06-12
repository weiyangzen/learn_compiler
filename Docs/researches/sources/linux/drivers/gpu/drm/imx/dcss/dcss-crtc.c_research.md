# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-crtc.c

## Purpose
This file implements the DCSS DRM CRTC, including vblank control, atomic enable/disable/flush behavior, context-loader commits, and vblank IRQ handling.

## Important APIs/Data Structures
- `struct dcss_crtc` is used from DCSS KMS headers and embeds a DRM CRTC plus primary plane and IRQ state.
- DRM CRTC funcs implement atomic state, page flip, and vblank callbacks.
- Helper funcs implement atomic begin, flush, enable, and disable.
- `dcss_crtc_init()` creates the primary plane, initializes the CRTC, and requests the vblank IRQ.

## Control Flow
Atomic enable powers the DCSS device via runtime PM, converts display mode to videomode, programs subsampler and DTG timing when needed, enables DTG/subsampler, and arms the context loader. Atomic flush arms vblank events and enables context-loader commits if DTG is active. Atomic disable disables planes, sends pending events, requests DTG/SS shutdown through a context-loader callback, waits for completion when needed, disables vblank, and autosuspends the device. Vblank enable/disable toggles DTG vblank and context-loader kick interrupts. The IRQ handler validates and clears DTG vblank, then handles vblank when context updates are flushed.

## Dependencies
- DRM atomic, vblank, CRTC, and plane helpers.
- Linux platform IRQ and runtime PM.
- DCSS device APIs for DTG, SS, CTXLD, and plane initialization.

## Integration Points
- `dcss_kms_attach()` calls `dcss_crtc_init()` through the KMS layer outside this work item.
- Context loader commits aggregate updates from DPR/scaler/DTG/subsampler modules.
- Runtime PM uses `dcss_dev_pm_ops` from `dcss-dev.c`.

## Risks
- Disable waits only 100 ms for DTG shutdown and logs timeout on failure.
- `pm_runtime_get_sync()` return value is not checked in atomic enable.
- Correct vblank delivery depends on both DTG IRQ validity and context-loader flushed state.

## Test/Build Signals
- IRQ request failures abort CRTC init.
- Runtime logs show DTG shutdown timeouts.
- Atomic modeset and vblank event behavior exercise this file.
