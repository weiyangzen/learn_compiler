# Research: sources/linux/drivers/gpu/drm/hisilicon/kirin/Makefile

## Purpose
- Defines kbuild object composition for the HiSilicon Kirin DRM driver.
- Splits the Kirin DRM master/ADE composite object from the standalone DesignWare DSI platform object.

## Important APIs/Data Structures
- `kirin-drm-y` aggregates `kirin_drm_drv.o` and `kirin_drm_ade.o`.
- `obj-$(CONFIG_DRM_HISI_KIRIN)` builds `kirin-drm.o` and `dw_drm_dsi.o`.

## Control Flow
- At build time, enabling `CONFIG_DRM_HISI_KIRIN` compiles the master/ADE composite and the DSI host driver.
- There is no runtime control flow in this file.

## Dependencies
- Driven entirely by the `DRM_HISI_KIRIN` Kconfig symbol.
- Assumes the DSI object is built alongside the master so component matching can bind the display pipeline.

## Integration Points
- Connects the ADE display controller, DRM master, and DSI host sources into the kernel build graph.
- A source rename or split must update this object list to avoid missing objects or stale build artifacts.

## Risks
- If `dw_drm_dsi.o` were omitted, the master driver could probe without its output component.
- Composite-object ordering is simple but still part of the link contract for exported module metadata and component symbols.

## Test/Build Signals
- Successful kbuild with `CONFIG_DRM_HISI_KIRIN=y/m` is the direct signal.
- Link failures around ADE driver data or DSI symbols would point back to this object list.
