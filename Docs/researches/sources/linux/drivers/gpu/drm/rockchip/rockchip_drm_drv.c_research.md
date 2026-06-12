# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_drm_drv.c

## Purpose
This file is the Rockchip DRM master driver. It allocates/registers the DRM device, binds all enabled Rockchip display subdrivers through the component framework, initializes shared GEM/fbdev/IOMMU support, registers subdriver platform drivers, and handles suspend/resume and shutdown.

## Important APIs/data structures
The central `drm_driver` is `rockchip_drm_driver`, with modeset/GEM/atomic features, dumb buffer creation, PRIME import, fbdev DMA ops, and GEM fops. Public helper APIs include `rockchip_drm_dma_attach_device()`, `rockchip_drm_dma_detach_device()`, `rockchip_drm_dma_init_device()`, `rockchip_drm_encoder_set_crtc_endpoint_id()`, and `rockchip_drm_endpoint_is_subdriver()`. `rockchip_sub_drivers[]` stores platform drivers selected by config.

## Control flow
Module init checks firmware-driver-only mode, fills `rockchip_sub_drivers[]` according to enabled Kconfig symbols, registers those platform drivers, then registers the display-subsystem platform driver. The platform probe validates OF `ports`, builds a component match list for preferred VOPs and registered subdrivers, and adds a component master. Master bind removes conflicting framebuffer owners, allocates the DRM device/private state, initializes mode config, binds all components, initializes IOMMU state, initializes vblank/polling, registers the DRM device, and sets up DRM clients. Unbind unregisters DRM, shuts down atomic state, unbinds components, cleans IOMMU, and drops the device.

## Dependencies
The file depends on DRM core, DRM client/fbdev/GEM DMA helpers, component framework, OF graph/platform helpers, aperture conflict removal, IOMMU APIs, optional ARM DMA-IOMMU integration, and local Rockchip fb/gem/driver headers.

## Integration points
Every Rockchip display block in the Makefile is conditionally registered here. Subdrivers call the exported helper functions to attach DMA/IOMMU devices, record CRTC endpoint IDs, and classify endpoints as internal subdrivers versus external bridges. The display-subsystem DT node is the root for component matching.

## Risks
`MAX_ROCKCHIP_SUB_DRIVERS` must stay large enough for all conditional subdrivers. Component matching relies on subdrivers being registered before the master and on device links being cleaned up when match construction fails. Shared IOMMU setup depends on selecting the correct first mapped device and domain geometry. Endpoint helpers have early returns that can leak OF node references in some error paths if callers exercise unusual graph states.

## Test/build signals
Build should be checked across config combinations for all optional subdrivers. Runtime signals include successful `rockchip-drm` probe, all enabled components binding, DRM device registration, vblank init matching CRTC count, fbdev/client setup, suspend/resume through mode config helpers, and clean unregistration on remove/shutdown.
