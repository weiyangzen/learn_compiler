# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_rgb.h

## Purpose
`rockchip_rgb.h` declares the optional RGB output helper API for Rockchip display controllers. It lets VOP/VOP2 code initialize and finalize an internal RGB encoder when `CONFIG_ROCKCHIP_RGB` is enabled, while providing harmless stubs when the feature is disabled.

## Important APIs/Data Structures
- `rockchip_rgb_init(struct device *dev, struct drm_crtc *crtc, struct drm_device *drm_dev, int video_port)` creates or discovers the RGB output object for a display controller video port.
- `rockchip_rgb_fini(struct rockchip_rgb *rgb)` tears down the RGB output object.
- The disabled-configuration stubs return `NULL` and perform no cleanup, allowing callers to compile without conditional logic.
- `struct rockchip_rgb` is opaque to callers.

## Control Flow
When RGB support is enabled, VOP/VOP2 call the real initializer during component bind and call fini during unbind. When disabled, calls compile to no-ops, so controllers continue without an internal RGB encoder.

## Dependencies
- Depends on `CONFIG_ROCKCHIP_RGB` to select real declarations versus inline stubs.
- Function signatures use `struct device`, `struct drm_crtc`, and `struct drm_device`; users include compatible kernel/DRM declarations.
- The implementation depends on DRM bridge/panel/encoder helpers and Rockchip endpoint filtering.

## Integration Points
- Included by `rockchip_drm_vop.c` and `rockchip_drm_vop2.c`.
- Integrates internal RGB outputs with DRM connectors and feeds Rockchip CRTC output state through the encoder atomic-check path.
- The `video_port` argument maps a VOP/VOP2 output port to an OF graph port.

## Risks
- Callers must treat `NULL` as "no RGB output" rather than an error, both when the feature is disabled and when no sink is present.
- Opaque type ownership means only `rockchip_rgb_fini()` should tear down objects returned by the initializer.
- If `CONFIG_ROCKCHIP_RGB` changes, build coverage must ensure VOP/VOP2 call sites remain valid in both configurations.

## Test/Build Signals
- Build both with and without `CONFIG_ROCKCHIP_RGB` to verify real and stub paths.
- Runtime coverage with RGB enabled should include successful bridge/panel attachment and cleanup.
- Runtime coverage with RGB disabled should confirm VOP/VOP2 bind proceeds without attempting RGB output setup.
