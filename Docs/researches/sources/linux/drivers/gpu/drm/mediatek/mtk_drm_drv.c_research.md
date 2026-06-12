# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_drm_drv.c

## Purpose

This file is the top-level MediaTek DRM platform driver. It defines SoC display pipeline layouts, probes MMSYS-backed display components, builds component match lists, initializes the DRM/KMS device, creates CRTCs, wires DMA allocation, registers all Mediatek sub-drivers, and handles system suspend/resume and shutdown.

## Important APIs/Data Structures

- Static path arrays describe main, external, and third CRTC pipelines for multiple SoCs.
- `struct mtk_mmsys_driver_data` instances map each compatible MMSYS or VDOSYS node to path arrays, routes, display size limits, shadow-register behavior, MMSYS ID, and multi-MMSYS count.
- `mtk_drm_of_ids` maps SoC compatibles to driver data.
- `mtk_ddp_comp_dt_ids` maps component compatibles to Mediatek DDP component types.
- Important functions include `mtk_drm_kms_init`, `mtk_drm_bind`, `mtk_drm_probe`, dynamic OF graph path builders, and module init/exit for the platform-driver array.
- The DRM driver uses GEM DMA helpers, fbdev DMA helpers, atomic mode config helpers, and custom single-plane framebuffer creation.

## Control Flow

- Module init registers the array of Mediatek component/platform drivers plus the top-level `mediatek-drm` driver.
- Probe allocates `struct mtk_drm_private`, identifies the parent MMSYS data, optionally clones and fills path data from device-tree graph endpoints, allocates multi-MMSYS private storage, creates the synthetic OVL adaptor device if the path needs it, scans sibling nodes for display components and the matching mutex, initializes DDP component descriptors, builds the component match list, enables runtime PM, and registers a component master.
- Master bind obtains the disp-mutex device, marks this MMSYS bound, waits until all required MMSYS private structures are present, allocates a DRM device only on the master, initializes KMS, removes conflicting framebuffer apertures, registers DRM, and starts DRM client setup.
- KMS init initializes mode config, binds all component devices across all MMSYS instances, creates CRTCs for main/ext/third paths, selects the first CRTC DMA device, configures DMA segment size, initializes vblank, polling, and mode-config reset.
- Remove/unbind and KMS deinit reverse component, DRM, PM, node-reference, and mutex-device state.

## Dependencies

- Linux component framework, platform/OF graph APIs, runtime PM, DMA mapping, aperture helpers, and module support.
- DRM core, atomic helpers, vblank, GEM DMA, fbdev DMA, framebuffer helpers, OF helpers, and client setup.
- Local Mediatek headers for CRTC creation, DDP component IDs/init, display component drivers, and private driver structures.
- Many component drivers listed in `mtk_drm_drivers`, including gamma, merge, OVL adaptor, OVL, RDMA, DPI, DSI, ETHDR, MDP RDMA, and padding.

## Integration Points

- This file is the central registry for Mediatek DRM sub-drivers and SoC path topology.
- Dynamic OF graph parsing can replace hardcoded path arrays for boards that describe display pipelines in device tree.
- The synthetic OVL adaptor device is created here and then treated as a DDP component.
- CRTC creation, DMA allocation, vblank, fbdev, and DRM registration all originate from this file.
- System PM hooks call DRM mode-config suspend/resume only on the selected DRM master.

## Risks

- Multi-MMSYS coordination is subtle: one MMSYS may bind before all private structures are available, and only the elected master allocates/registers the DRM device.
- Dynamic path building must terminate at a valid display output component; malformed OF graphs can lead to invalid paths or missing components.
- Component match lists mix externally-probed components with locally initialized DDP descriptors, so missing compatible entries can produce deferred or partial probe behavior.
- The visible source snapshot contains likely build defects: an extra `}` after `compare_dev()`, a duplicated `ext_len` initializer, and a duplicated `DDP_COMPONENT_DSI3` switch case.
- `mtk_drm_shutdown()` assumes `private->drm` is valid, which may not hold for non-master or partially bound devices.

## Test/Build Signals

- A full build is mandatory because this file aggregates all Mediatek DRM driver symbols and visible syntax defects in the snapshot should fail quickly.
- Probe tests should cover hardcoded-path SoCs, OF-graph-built paths, single-MMSYS and multi-MMSYS devices, and OVL adaptor creation.
- KMS tests should verify CRTC count/path ordering, connector routing, DMA device selection, framebuffer creation rejection for multi-plane buffers, vblank init, and fbdev setup.
- Suspend/resume and shutdown tests should run on both master and non-master MMSYS instances.
