# Research: sources/linux/drivers/gpu/drm/vc4/vc4_drv.c

## Purpose

`vc4_drv.c` is the top-level VC4/VC5 DRM driver entry point. It defines the DRM driver structures, VC4 render ioctls, file open/close handling, dumb-buffer behavior, component-master binding, generation selection, DMA setup, firmware handoff, KMS/GEM initialization, platform driver registration, and module lifecycle.

## Important APIs and Data Structures

- `vc4_drm_driver` supports modeset, atomic, GEM, render, and syncobj features for VC4 Gen4 with V3D render ioctls.
- `vc5_drm_driver` supports modeset, atomic, and GEM for newer display-only generations handled here.
- `vc4_drm_ioctls` maps VC4 userspace ioctls to GEM, command submission, wait, tiling, hang-state, madvise, get-param, and perfmon handlers.
- `vc4_ioremap_regs()` is a shared platform-register mapping helper.
- `vc4_dumb_fixup_args()` normalizes dumb-buffer pitch and size; `vc5_dumb_create()` uses it before DMA dumb allocation.
- `component_drivers` lists the child drivers participating in the VC4 component device.

## Control Flow

Module init refuses to load when firmware-only DRM drivers are requested, registers all component platform drivers, and then registers the master `vc4-drm` platform driver. The master probe scans already-created platform devices for all component drivers and builds a component match list before registering `vc4_drm_ops`.

During master bind, the driver selects VC4 or VC5 DRM ops from OF match generation data, sets coherent DMA masks, configures DMA ranges from a matching HVS/V3D node, allocates `struct vc4_dev`, and performs generation-specific setup. Gen4 initializes BO cache and GEM scheduling; all generations initialize mode config. If Raspberry Pi firmware is present, the driver tells it display ownership is done, removes conflicting aperture devices, binds all components, creates additional planes, loads KMS, disables boot-time CRTCs, registers the DRM device, and sets up the RGB565 DRM client/fbdev path.

Open and close are Gen4 render-specific. Open allocates `struct vc4_file`, initializes perfmon file state, and stores it in `file->driver_priv`. Close drops a per-file binner BO reference if needed, closes perfmon state, and frees the private object.

## Dependencies

This file depends on Linux platform, component, OF, DMA, aperture, module, clock, runtime PM, and Raspberry Pi firmware APIs. It uses DRM core, atomic helper shutdown, fbdev DMA, GEM DMA helpers, vblank, and client setup. VC4 internals include BO cache, GEM init, KMS load, CRTC boot disable, V3D PM/register access for get-param, perfmon lifecycle, and all component platform drivers declared in `vc4_drv.h`.

## Integration Points

- The exported `vc4_drm_driver` and `vc5_drm_driver` are referenced by allocation and shared declarations in `vc4_drv.h`.
- Child drivers (`hvs`, `hdmi`, `vec`, `dpi`, `dsi`, `txp`, `crtc`, `v3d`) bind into the master through Linux component framework.
- UAPI integration is through `uapi/drm/vc4_drm.h` ioctls and `DRM_IOCTL_DEF_DRV`.
- Firmware integration uses `RPI_FIRMWARE_NOTIFY_DISPLAY_DONE` to stop the firmware display driver before DRM takes over.
- Debugfs integration is wired into both DRM driver structures when enabled.

## Risks

Generation checks are important: render ioctls and file-private perfmon state are only valid for Gen4, while newer generations use the VC5 driver without render features. Component binding order is documented as constrained by HVS, TXP, and HDMI dependencies; reordering can break possible-CRTC setup or HDMI capability discovery. Error paths clear platform driver data but rely on managed DRM/device actions for most cleanup. There is a duplicated `.num_ioctls` assignment in `vc4_drm_driver`, which is harmless but easy to misread.

## Test and Build Signals

Build signals include successful module compilation with all referenced component drivers and optional debugfs. Runtime signals include platform matching for `brcm,bcm2835-vc4`, `brcm,cygnus-vc4`, `brcm,bcm2711-vc5`, or `brcm,bcm2712-vc6`; successful component binding; firmware handoff without fatal errors; DRM device registration; fbdev/client setup; and working Gen4 render ioctls when V3D is probed.
