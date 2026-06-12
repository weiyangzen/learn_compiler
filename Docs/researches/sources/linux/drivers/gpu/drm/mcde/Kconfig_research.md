# Research: sources/linux/drivers/gpu/drm/mcde/Kconfig

## Purpose
This Kconfig entry controls whether the ST-Ericsson MCDE DRM/KMS driver is built. It encodes platform prerequisites and selects helper subsystems needed by the MCDE display, DSI bridge, DMA GEM, panel bridge, and client setup code.

## Important APIs and Data Structures
The key symbol is `DRM_MCDE`, a tristate option described as DRM support for the ST-Ericsson MCDE Multi-Channel Display Engine. It selects `MFD_SYSCON`, `DRM_CLIENT_SELECTION`, `DRM_MIPI_DSI`, `DRM_BRIDGE`, `DRM_PANEL_BRIDGE`, `DRM_KMS_HELPER`, and `DRM_GEM_DMA_HELPER`.

## Control Flow
When enabled as built-in or module, this symbol allows the Makefile to build `mcde_drm.o`. Dependency checks require DRM, CMA, OF, common clocks, and either ARM or compile-test support, preventing the driver from being offered on unsupported configurations.

## Dependencies
The entry depends on `DRM`, `CMA`, `ARM || COMPILE_TEST`, `OF`, and `COMMON_CLK`. These dependencies match the source code's use of device tree child devices, DMA GEM helpers, regulators/clocks, DSI host/bridge APIs, and syscon regmap access for DSI reset.

## Integration Points
This file integrates MCDE with the Linux DRM Kconfig tree. Its selects must stay aligned with includes and helper calls in `mcde_drv.c`, `mcde_display.c`, `mcde_dsi.c`, and `mcde_clk_div.c`.

## Risks
Missing selects would surface as link or compile failures when helper APIs are used. Overly broad selects can pull in unnecessary DRM features. The `CMA` dependency reflects DMA framebuffer allocation assumptions and must remain valid if memory management changes.

## Test and Build Signals
Useful signals are `allyesconfig`, ARM defconfig coverage, and `COMPILE_TEST` builds with `CONFIG_DRM_MCDE=m/y`. Module builds should produce `mcde_drm.ko` as stated in the help text.
