# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/Makefile

## Purpose
This Makefile maps the IPUv3 i.MX DRM Kconfig symbols to built objects. It defines the core `imxdrm` composite and optional display output modules.

## Important APIs/Data Structures
`imxdrm-objs` contains `imx-drm-core.o`, `ipuv3-crtc.o`, and `ipuv3-plane.o`. `obj-$(CONFIG_DRM_IMX)` builds `imxdrm.o`. Optional objects are `parallel-display.o`, `imx-tve.o`, `imx-ldb.o`, and `dw_hdmi-imx.o`.

## Control Flow
There is no runtime control flow. The build flow links core DRM, CRTC, and plane code together whenever `CONFIG_DRM_IMX` is enabled, then conditionally includes output drivers according to their Kconfig symbols.

## Dependencies
The Makefile depends on Kbuild variables from `Kconfig`. It assumes the core object list provides symbols shared by optional drivers, especially `imx_drm_encoder_parse_of()` and IPUv3 plane/CRTC APIs.

## Integration Points
The file is the build integration point between the main IPUv3 DRM driver and optional bridge/connector drivers. `dw_hdmi-imx.o` is separate from `imxdrm.o`, matching its standalone platform-driver registration.

## Risks
Adding a new source file to the driver requires updating either `imxdrm-objs` or an `obj-*` line. Because output drivers are not linked into `imxdrm.o`, exported symbols needed by them must remain exported.

## Test/Build Signals
Successful builds should produce `imxdrm.o` with core, CRTC, and plane symbols. Enabling each optional Kconfig symbol should add exactly one corresponding object to the build.
