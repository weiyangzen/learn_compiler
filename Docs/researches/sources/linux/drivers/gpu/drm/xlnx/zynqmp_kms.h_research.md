# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_kms.h

## Purpose
Declares the DRM/KMS state object and lifecycle APIs for the ZynqMP DisplayPort Subsystem.

## Important APIs/Data Structures
`struct zynqmp_dpsub_drm` embeds the subsystem pointer, DRM device, layer planes, CRTC, and encoder. Public APIs are `zynqmp_dpsub_drm_handle_vblank()`, `zynqmp_dpsub_drm_init()`, and `zynqmp_dpsub_drm_cleanup()`.

## Control Flow
There is no executable flow. DP IRQ code calls vblank handling, and the platform subsystem calls DRM init/cleanup around probe/remove.

## Dependencies
The header includes DRM CRTC/device/encoder/plane definitions and `zynqmp_dpsub.h` for layer count and subsystem types.

## Integration Points
This is the KMS contract between platform probe, DP IRQ handling, and the DRM implementation. It exposes the embedded DRM objects needed by other submodules through `dpsub->drm`.

## Risks
Because the DRM device is embedded in `struct zynqmp_dpsub_drm`, lifetime is tied to DRM managed allocation and the release action that frees the parent subsystem.

## Test/Build Signals
Compile-time validation catches struct layout and prototype mismatches. Runtime validation comes from DRM registration, vblank IRQ handling, and cleanup paths.
