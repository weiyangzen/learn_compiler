# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_writeback.h

## Purpose
This header exposes the R-Car DU writeback connector hooks used by CRTC and VSP code, with no-op or failure stubs when writeback is disabled.

## Important APIs and Data Structures
The API consists of `rcar_du_writeback_init()`, `rcar_du_writeback_setup()`, and `rcar_du_writeback_complete()`. It forward-declares `struct rcar_du_crtc`, `struct rcar_du_device`, and VSP writeback configuration.

## Control Flow
The header contains conditional inline control flow only for the disabled configuration. With `CONFIG_DRM_RCAR_WRITEBACK` disabled, initialization returns `-ENXIO` and setup/completion do nothing.

## Dependencies
It includes DRM plane declarations and relies on VSP1 writeback config types being visible to C files that pass concrete pointers.

## Integration Points
R-Car CRTC setup can call initialization for per-CRTC writeback support. VSP atomic flush passes a writeback config through this API, and the VSP completion callback signals completion through the header entry point.

## Risks
Callers must handle disabled writeback cleanly. The setup API accepts an externally allocated `vsp1_du_writeback_config`; the implementation assumes connector state and job private data are consistent after atomic validation.

## Test and Build Signals
Compile coverage should include enabled and disabled `CONFIG_DRM_RCAR_WRITEBACK` builds. Runtime signal for enabled builds is presence of a DRM writeback connector and successful writeback jobs.
