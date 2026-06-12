# Research: sources/linux/drivers/gpu/drm/mediatek/Makefile

## Purpose
This Makefile defines the MediaTek DRM build composition. It aggregates the core display pipeline objects into `mediatek-drm.o` and separately registers HDMI, HDMI v2, CEC, DDC, and DisplayPort objects under their Kconfig symbols.

## Important APIs and Data Structures
`mediatek-drm-y` lists the core CRTC, DDP component, display block, DRM driver, DSI/DPI, ETHDR, MDP RDMA, padding, and plane objects. `obj-$(CONFIG_DRM_MEDIATEK)` emits the core module. HDMI-related `obj-*` lines add `mtk_cec.o`, `mtk_hdmi.o`, `mtk_hdmi_ddc.o`, `mtk_hdmi_common.o`, and v2 equivalents; DP adds `mtk_dp.o`.

## Control Flow
Kbuild compiles listed objects and links them into either built-in code or modules based on the selected symbols. Core pipeline object order ensures shared code such as CRTC and component abstractions is linked with all display block implementations.

## Dependencies
All feature dependencies are declared in `Kconfig`; this file depends on those symbols to decide which objects participate in the build.

## Integration Points
The file is the build integration point for the MediaTek DRM folder. The listed core objects satisfy cross-file references from `mtk_crtc.c`, `mtk_ddp_comp.c`, and the display block drivers declared in `mtk_disp_drv.h`.

## Risks
Forgetting to add a new display component object to `mediatek-drm-y` causes unresolved symbols when its functions are referenced in `mtk_ddp_comp.c` or driver registration code. Moving optional output code between core and per-symbol lists can change module dependencies and exported namespace needs.

## Test and Build Signals
Successful `CONFIG_DRM_MEDIATEK=m/y` builds and optional HDMI/DP module builds are the key signals. Link failures are the most direct indicator that this object list has drifted from source references.
