# Research: sources/linux/drivers/gpu/drm/radeon/radeon_kms.h

## Purpose
This private header exposes the Radeon KMS vblank callback prototypes used across the driver. It is intentionally small and limits the shared KMS surface to frame counter and vblank enable/disable functions.

## Important APIs/data structures
- `radeon_get_vblank_counter_kms(struct drm_crtc *crtc)` returns the adjusted frame counter for a CRTC.
- `radeon_enable_vblank_kms(struct drm_crtc *crtc)` enables vblank IRQ state.
- `radeon_disable_vblank_kms(struct drm_crtc *crtc)` disables vblank IRQ state.

## Control flow
There is no executable control flow in this header. It provides include guards and function declarations so DRM driver setup and IRQ/vblank code can call into the implementations in `radeon_kms.c`.

## Dependencies
The prototypes require DRM CRTC types and Radeon code that has already included appropriate DRM headers before use. The header avoids pulling in large dependencies itself.

## Integration points
`radeon_irq_kms.c` includes this header while setting up vblank/IRQ handling. The DRM driver callback table can reference these functions through the KMS layer, while the implementations coordinate with `rdev->irq` and scanout state.

## Risks
Because this is a private ABI inside the driver, prototype drift with `radeon_kms.c` would break the build. Keeping the header narrow reduces the risk of include-order or dependency cycles.

## Test/build signals
The main signal is compile-time: KMS/IRQ objects should build without implicit declaration warnings or type mismatches. Runtime behavior is covered by the `radeon_kms.c` vblank paths.
