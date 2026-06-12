# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_drm.h

## Purpose
Declares the Verisilicon DRM device wrapper and internal DRM lifecycle/IRQ APIs.

## Important APIs/Data Structures
`struct vs_drm_dev` embeds `struct drm_device`, stores the owning `struct vs_dc`, and keeps an array of `struct vs_crtc *` indexed by `VSDC_MAX_OUTPUTS`. Public internal functions are `vs_drm_initialize()`, `vs_drm_finalize()`, `vs_drm_shutdown_handler()`, and `vs_drm_handle_irq()`.

## Control Flow
The header defines call contracts. Platform probe invokes initialize/finalize/shutdown, and the top-level IRQ handler invokes IRQ handling.

## Dependencies
Includes platform device, Linux types, and DRM device headers. It references `VSDC_MAX_OUTPUTS`, so consumers need the DC definitions in scope.

## Integration Points
Shared by `vs_dc.c`, `vs_drm.c`, and CRTC/IRQ consumers. It is the bridge between platform-owned `struct vs_dc` and DRM-owned objects.

## Risks
The CRTC array is the IRQ dispatch table; null or stale entries can drop vblank events. Header include ordering must provide `VSDC_MAX_OUTPUTS` in files that need full struct layout.

## Test/Build Signals
Compile catches declaration mismatches. Runtime signals are successful DRM lifecycle transitions and vblank dispatch through `crtcs[]`.
