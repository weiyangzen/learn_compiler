# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-drv.h

## Purpose
This header defines the aggregate i.MX8 DC DRM device, subdevice discovery helper, and cross-file prototypes for DC KMS, CRTC, plane, and component drivers.

## Important APIs/Data Structures
- `struct dc_drm_device`: embeds `drm_device` and arrays for CRTCs, planes, encoders, constant frames, display engines, external destinations, frame generators, fetch units, layer blends, pixel engine, and timing controllers.
- `struct dc_subdev_info`: maps resource start addresses to hardware IDs.
- `to_dc_drm_device()` converts `drm_device` to DC container.
- `dc_subdev_get_id()` resolves instance IDs from MMIO resources.
- Extern platform-driver declarations for all DC subcomponents.

## Control Flow
Subcomponent bind functions use `dc_subdev_get_id()` to place themselves in the correct array of `dc_drm_device`. The master driver and KMS code call the declared init/uninit functions during bind and teardown.

## Dependencies
- Linux container, resource, platform, and type headers.
- DRM device and encoder headers.
- Local display-engine, KMS, and pixel-engine headers.

## Integration Points
- Central ownership structure shared by `dc-drv.c`, `dc-kms.c`, CRTC/plane code, and every component bind function.
- Platform-driver externs let `dc-drv.c` register the full driver set as one module.

## Risks
- Fixed array sizes assume two displays, two display fetch units, and four layer blends.
- Resource-start ID mapping is brittle across SoC variants or device-tree changes.
- The aggregate struct stores raw pointers that must be populated before runtime init paths use them.

## Test/Build Signals
- Compile errors catch missing prototypes or platform-driver symbols.
- Component bind logs reveal ID lookup failures.
