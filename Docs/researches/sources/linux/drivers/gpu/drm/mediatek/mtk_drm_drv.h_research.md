# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_drm_drv.h

## Purpose

This header defines the private top-level data contracts for the MediaTek DRM driver. It provides CRTC path identifiers, synthetic DRM-only component IDs, MMSYS path metadata, the per-MMSYS private state object, and extern declarations for Mediatek display sub-drivers.

## Important APIs/Data Structures

- `MAX_CONNECTOR` is defined as 2 for connector accounting elsewhere in the driver family.
- `DDP_COMPONENT_DRM_OVL_ADAPTOR` and `DDP_COMPONENT_DRM_ID_MAX` extend the hardware DDP component ID space with the synthetic OVL adaptor.
- `enum mtk_crtc_path` names `CRTC_MAIN`, `CRTC_EXT`, `CRTC_THIRD`, and `MAX_CRTC`.
- `struct mtk_drm_route` maps a CRTC ID to a route DDP component for connector routing.
- `struct mtk_mmsys_driver_data` describes display paths, route tables, shadow-register support, MMSYS identity/count, and mode-config size limits.
- `struct mtk_drm_private` stores DRM device ownership, bind/master state, device and node references, component descriptors, active driver data, suspend state, mailbox index, and multi-MMSYS private pointers.

## Control Flow

- There is no executable control flow in this header.
- `mtk_drm_drv.c` fills `struct mtk_mmsys_driver_data` from static tables or dynamic OF graph parsing, stores it in `struct mtk_drm_private`, and uses these fields during probe, bind, KMS init, CRTC creation, and cleanup.
- Extern platform-driver declarations allow `mtk_drm_drv.c` to register all sub-drivers through a single `platform_register_drivers()` call.

## Dependencies

- Includes `linux/io.h` and local `mtk_ddp_comp.h` for component IDs and `struct mtk_ddp_comp`.
- Forward declarations avoid requiring full DRM and device definitions in the header.
- The extern declarations depend on matching definitions in the corresponding Mediatek display component source files.

## Integration Points

- All listed source files in this work item that export platform drivers are referenced through this header or participate in structures defined here.
- The synthetic OVL adaptor ID is shared between `mtk_drm_drv.c` and `mtk_disp_ovl_adaptor.c`.
- CRTC path identifiers coordinate SoC path arrays, dynamic OF graph endpoint IDs, and CRTC creation order.
- `struct mtk_drm_private` is the shared private object attached to each `mediatek-drm` platform device.

## Risks

- `DDP_COMPONENT_DRM_OVL_ADAPTOR` is defined as `DDP_COMPONENT_ID_MAX + 1`, leaving a gap at `DDP_COMPONENT_ID_MAX`; array sizing and ID validation must consistently use `DDP_COMPONENT_DRM_ID_MAX`.
- `struct mtk_mmsys_driver_data *data` in `mtk_drm_private` can point either to static const data cast away from const or to a devm-allocated mutable clone, so writers must know which case they are in.
- Adding a new component driver requires both a real platform-driver definition and an extern here if it should be registered by the top-level driver.
- Multi-MMSYS state is represented by pointer arrays without ownership details in the type, so lifecycle is enforced by `mtk_drm_drv.c` conventions.

## Test/Build Signals

- Compilation of `mtk_drm_drv.c` validates enum values, array sizes, and extern platform-driver symbols.
- Adding new CRTC paths or synthetic components should be accompanied by checks that `comp_node` and `ddp_comp` arrays remain correctly sized.
- Build failures for missing extern symbols usually indicate a sub-driver was removed from the build or not defined with the expected name.
