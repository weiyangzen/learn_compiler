# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_drv.c

## Purpose
This file is the main omapdrm DRM platform driver. It initializes the DRM device, GEM, mode config, global atomic state, hardware overlays, display pipelines, vblank, debugfs/fbdev hooks, IOCTLs, PM hooks, and module-level DSS/DMM driver registration.

## Important APIs/Data Structures
Important functions include `omap_atomic_commit_tail()`, `omap_atomic_check()`, global state helpers `omap_get_global_state()` and `omap_get_existing_global_state()`, pipeline connect/disconnect and modeset init/fini helpers, IOCTL handlers, `omapdrm_init()`, `omapdrm_cleanup()`, platform probe/remove/shutdown/PM callbacks, and module init/exit. Important data structures are `struct omap_drm_private`, `struct omap_drm_pipeline`, `struct omap_global_state`, `struct drm_driver omap_drm_driver`, and `drivers[]` containing `omap_dmm_driver` and the main platform driver.

## Control Flow
Module init initializes DSS and registers DMM plus omapdrm platform drivers. Platform probe sets a 32-bit DMA mask, allocates private state, and calls `omapdrm_init()`. DRM init allocates the DRM device, wires DSS/DISPC pointers, detects SoC revision, creates a workqueue, initializes GEM, mode config, global atomic state, overlays, modeset objects, vblank, polling, registers the DRM device, and sets up fbdev. Modeset init waits for DSS stack readiness, creates zorder property, connects DSS outputs, creates planes, encoders, bridge chains, connectors, and CRTCs, sorts pipelines by DT alias, and installs IRQ handling. Atomic commit tail sequences modeset disables, modeset enables/plane commits with an OMAP3 special case, waits for completion, and cleans planes. Cleanup reverses registration, helpers, atomic shutdown, modeset, overlays, global state, GEM, workqueue, pipelines, and DRM device refcounting.

## Dependencies
It depends on DRM atomic/bridge/connector/driver/GEM/vblank helpers, Linux DMA/platform/OF/sort/SoC APIs, and local OMAP GEM, plane, overlay, CRTC, encoder, IRQ, fbdev, DMM/TILER, DSS, and DISPC helpers.

## Integration Points
This file is the root of the omapdrm stack. It consumes registered DSS outputs from HDMI/SDI/VENC/DSI/DPI drivers, creates DRM KMS objects, exposes OMAP DRM IOCTLs, registers debugfs through the driver struct, starts fbdev emulation, and registers the DMM platform driver alongside the DRM driver.

## Risks
Pipeline assumptions are strict: one connector/encoder/CRTC/primary plane per connected output, one display per DISPC channel, and enough overlays/managers for connected outputs. Atomic commit ordering has a non-OMAP3 workaround and an OMAP3 exception. Z-order normalization accounts for dual-overlay planes by incrementing normalized positions, so plane ordering bugs can affect composition. Error unwinding must avoid leaking connected outputs or DRM objects. `OMAP_BO_USER_MASK` restricts userspace GEM flags; IOCTL compatibility depends on UAPI expectations.

## Test/Build Signals
Build signals include successful linkage with all local omapdrm subsystems. Runtime signals include module load, DSS stack readiness, connected outputs becoming DRM connectors, planes/CRTCs registered, vblank initialized, atomic commits completing without timeout warnings, GEM IOCTLs working, fbdev setup when enabled, suspend/resume success, and clean module unload.
