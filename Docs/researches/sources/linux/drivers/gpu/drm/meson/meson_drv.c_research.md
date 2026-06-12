# Research: sources/linux/drivers/gpu/drm/meson/meson_drv.c

## Purpose
`meson_drv.c` is the master DRM platform driver for Amlogic Meson display hardware. It allocates and registers the DRM device, maps VPU/HHI resources, initializes shared `meson_drm` state, sets up canvas IDs, initializes hardware blocks and encoders, creates planes/CRTC, handles vsync IRQs, manages component binding for HDMI glue, and implements suspend/resume/shutdown.

## Important APIs/Data Structures
The file defines mode config callbacks, DRM driver metadata, `meson_irq()`, dumb-buffer creation, connector availability checks, VPU initialization, SoC/package limits, master bind/unbind, PM callbacks, and the platform driver.
`struct meson_drm_match_data` from `meson_drv.h` supplies the VPU family and AFBCD ops for each compatible. Local match data cover GXBB, GXL, GXM, and G12A.

## Control Flow
Probe scans OF endpoints, builds a component match for supported DW-HDMI child devices, directly binds without components if endpoints exist but no component match is required, or registers as a component master.
Master bind checks for available connectors, allocates the DRM device and private state, maps `vpu` and `hhi`, initializes HHI regmap, obtains canvas service and allocates canvas IDs, initializes vblank, applies SoC limits, removes conflicting framebuffers, initializes DRM mode config, initializes VPU/VENC/VPP/VIU/AFBCD, probes encoders, binds components if needed, creates planes/overlay/CRTC, requests vsync IRQ, resets mode config, initializes polling, registers the DRM device, and starts DRM clients.
Unbind unregisters DRM, stops polling, performs atomic shutdown, frees IRQ/canvas IDs, removes encoders, unbinds components, and exits AFBCD. Suspend/resume use DRM mode config helpers and reinitialize hardware blocks on resume. Shutdown stops polling and performs atomic shutdown.

## Dependencies
The driver depends on DRM core, atomic helpers, GEM DMA helpers, framebuffer helpers, client setup, OF graph/component helpers, regmap MMIO, aperture helpers, Meson canvas, and local Meson modules for planes, overlay, CRTC, encoders, VIU/VPP/VENC/VCLK/RDMA/AFBCD.

## Integration Points
This is the root integration point for the Meson DRM subsystem. It provides `struct meson_drm` to all submodules, routes the platform IRQ to `meson_crtc_irq()`, binds DW-HDMI components when present, probes CVBS/HDMI/DSI encoders, and registers the final DRM device with userspace.

## Risks
Bind error paths are complex because canvas IDs, AFBCD, encoders, components, IRQ, and DRM device lifetime must unwind in the right order. Connector availability checks gate probe, so DT graph errors can prevent the driver from binding. Component mode and direct-bind mode must both work. Resume reinitializes hardware but relies on DRM helpers and submodules to restore state. Shared HHI register mapping is intentionally direct MMIO/regmap rather than exclusive ownership.

## Test/Build Signals
Build signals include successful core Meson DRM linkage across all objects in the Makefile and optional component builds. Runtime signals include connector detection, canvas allocation, DRM device registration, fbdev/client setup, vsync IRQ delivery, page flips, CVBS/HDMI/DSI encoder availability per SoC, AFBCD init on GXM/G12A, clean suspend/resume, and clean unbind/shutdown without leaked IRQs or canvas IDs.
