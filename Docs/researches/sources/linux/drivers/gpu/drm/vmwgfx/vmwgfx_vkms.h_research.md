# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_vkms.h

## Purpose
This header declares the vmwgfx virtual KMS vblank and CRC interface used by display code. It provides device, CRTC, vblank, CRC, and locking entry points implemented in `vmwgfx_vkms.c`.

## Important APIs/data structures
The header forward-declares DRM and vmwgfx types and exposes functions for `vmw_vkms_init()`, cleanup, CRTC init/cleanup, atomic begin/flush/enable/disable, vblank timestamp and enable/disable callbacks, CRC source operations, active CRC surface assignment, and modeset/vblank lock control.

## Control flow
Display initialization calls device and CRTC init routines. CRTC funcs call timestamp and vblank enable/disable hooks. Atomic KMS hooks call begin/flush/enable/disable wrappers. CRC debugfs paths call source query/verify/set helpers, while STDU atomic flush updates the current CRC surface.

## Dependencies
The header depends on Linux hrtimer and type declarations, DRM atomic/CRTC forward declarations, and vmwgfx private/surface forward declarations.

## Integration points
`vmwgfx_stdu.c` is the primary consumer, wiring these functions into DRM CRTC funcs and helper funcs. The implementation also interacts with DRM debugfs CRC infrastructure and vmwgfx display-unit state stored outside this header.

## Risks
Callers must hold the expected VKMS lock state when setting the CRC surface. Vblank functions return errors when VKMS is disabled, so CRTC users must tolerate disabled virtual vblank behavior. Cleanup ordering must cancel timers/work before display-unit memory is freed.

## Test/build signals
Build signals are references from vmwgfx STDU and DRM CRTC callback tables. Runtime signals include successful vblank enable/disable, timestamp queries, CRC source enumeration, CRC capture, and CRTC cleanup without pending work warnings.
