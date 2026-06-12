# Research: sources/linux/drivers/gpu/drm/tegra/drm.c

## Purpose

`drm.c` is the core Tegra DRM host1x driver. It allocates and registers the DRM device, coordinates subdevice initialization, configures mode-setting and atomic commit behavior, exposes GEM/syncpoint/channel ioctls for staging UAPI, manages host1x job submission, handles IOMMU/carveout allocation, and registers all Tegra DRM platform drivers.

## Important APIs and Data Structures

- `struct tegra_drm` from `drm.h` is allocated here and attached to `drm->dev_private`.
- `tegra_drm_submit()` validates and submits legacy host1x jobs using `struct tegra_drm_context`, command buffers, relocations, syncpoints, and host1x job APIs.
- `tegra_drm_register_client()` and `tegra_drm_unregister_client()` manage Tegra DRM render clients and shared host1x channels.
- `host1x_client_iommu_attach()` and `host1x_client_iommu_detach()` attach subdevices to the shared DRM IOMMU domain when required.
- `tegra_drm_alloc()` and `tegra_drm_free()` allocate low-level memory either from physical low DMA pages or from an IOMMU carveout.
- `tegra_drm_driver` defines DRM driver features, file operations, GEM import, dumb buffer creation, fbdev hook, ioctls, debugfs, open, and postclose.
- `host1x_drm_driver` is the aggregate host1x driver whose subdevice match table covers display, engines, and accelerators.

## Control Flow

Module init first refuses firmware-only DRM mode, registers the host1x DRM driver, then registers the component platform drivers. Host1x probe allocates the DRM device and `struct tegra_drm`, optionally creates an IOMMU domain, initializes mode config, sets atomic helpers, initializes polling, calls `host1x_device_init()` to bind subdevices, derives maximum coordinate masks from registered CRTCs, sets up IOVA/carveout state if explicit IOMMU attachment was used, prepares the display hub when present, initializes vblank, resets mode config, removes conflicting firmware framebuffers if modesetting CRTCs exist, registers the DRM device, and starts DRM clients.

The atomic commit tail delegates to nvdisplay hub commit flow when `tegra->hub` is present; otherwise it uses DRM runtime-PM atomic helper commit. After the helper flow it calls `tegra_crtc_atomic_post_commit()` for each old CRTC.

DRM open allocates per-file private state with legacy IDR contexts, new xarray contexts, syncpoints, and a mutex. Postclose cleans legacy contexts, closes new UAPI state, destroys IDRs, and frees private state. Staging ioctls create GEM buffers, map offsets, read/increment/wait syncpoints, open/close clients, get syncpoint IDs/bases, submit jobs, and set/get tiling or flags. `tegra_drm_submit()` copies user command buffers/relocations/syncpoint data, validates gather sizes and offsets, pins the job, submits it, returns the fence threshold, and releases GEM references.

Remove unregisters the DRM device, shuts down atomic state, exits host1x subdevices, tears down display hub and IOMMU state, frees `tegra`, and drops the DRM device reference.

## Dependencies

This file depends on Linux module, host1x, platform, IOMMU, IOVA, IDR/xarray, PM runtime, aperture, and optional ARM DMA-IOMMU APIs. DRM dependencies include atomic, vblank, debugfs, ioctl, GEM PRIME, framebuffer, client setup, and fbdev support. Local dependencies are `dc.h`, `drm.h`, `gem.h`, and `uapi.h`, plus display hub and engine platform drivers declared through `drm.h`.

## Integration Points

- Owns registration order for display hub, DC, HDMI, DSI, DPAUX, SOR, GR2D, GR3D, VIC, NVDEC, and NVJPG platform drivers.
- Host1x subdevice table determines which OF nodes join the aggregate DRM device.
- DC post-commit bandwidth handling is invoked from the global atomic tail.
- Client registration connects render engines to userspace channel ioctls and shared host1x channels.
- IOMMU policy determines whether GEM and pushbuffer allocations use explicit IOVA management or physical addresses.

## Risks

- Legacy submit validation is security-sensitive because user-provided command buffers, relocations, handles, offsets, and syncpoints are converted into host1x jobs.
- IOMMU policy intentionally avoids inconsistent host1x/client mappings; device-tree integration errors can still create mismatched DMA behavior.
- The explicit IOMMU path reserves the top 64 MiB as a carveout and initializes DRM MM for the rest; aperture math must remain correct for SoC DMA masks.
- If no CRTC registers, the driver clears modeset/atomic features while still exposing render functionality; userspace expectations must handle this.
- Error unwinding across mode config, host1x subdevice init, display hub preparation, vblank init, IOMMU domains, and DRM registration is complex.

## Test and Build Signals

Build signals include module init with all listed platform driver symbols, staging ioctl compilation under `CONFIG_DRM_TEGRA_STAGING`, and optional debugfs/fbdev paths. Runtime signals include successful `drm_dev_register()`, vblank init, aperture conflict removal, host1x subdevice binding, IOMMU aperture debug logs, GEM/channel/syncpoint ioctl behavior, debugfs `framebuffers` and `iova` files, and clean suspend/resume/shutdown through DRM mode-config helpers.
