# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/Kconfig

## Purpose
This Kconfig file exposes the IPUv3-based i.MX DRM driver and its optional display output components. It defines the main `DRM_IMX` option plus parallel display, TVE, LDB, and HDMI options.

## Important APIs/Data Structures
The relevant symbols are `DRM_IMX`, `DRM_IMX_PARALLEL_DISPLAY`, `DRM_IMX_TVE`, `DRM_IMX_LDB`, and `DRM_IMX_HDMI`. They select DRM helpers such as KMS helper, DMA GEM helper, bridge connector support, panel bridge support, display helpers, regmap MMIO, MFD syscon, and DW HDMI.

## Control Flow
Kconfig does not execute at runtime. Its dependency flow makes `DRM_IMX` depend on DRM, `ARCH_MXC || COMPILE_TEST`, and `IMX_IPUV3_CORE`. Output drivers depend on `DRM_IMX`, while HDMI also depends on OF and selects `DRM_DW_HDMI`.

## Dependencies
The main driver requires the IPUv3 core. TVE and LDB require `COMMON_CLK`. LDB requires `MFD_SYSCON` and bridge/panel helper selections. Parallel display selects legacy i.MX bridge support and display helper support. HDMI selects the shared Synopsys DesignWare HDMI bridge driver.

## Integration Points
These symbols control which objects in the adjacent Makefile are built. They also define which optional component drivers can participate in the `imx-drm-core.c` component master graph.

## Risks
Missing selected helpers will appear as compile failures in output drivers, not in this file. Optional output drivers can be disabled independently, so device trees that require a disabled output component will fail probe or defer at runtime.

## Test/Build Signals
Build signals include `CONFIG_DRM_IMX=m/y` producing `imxdrm.o`, and each optional symbol producing its corresponding bridge/output object. `COMPILE_TEST` should allow non-MXC compile coverage when dependencies are satisfied.
