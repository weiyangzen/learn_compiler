# Research: sources/linux/drivers/gpu/drm/mxsfb/Kconfig

## Purpose
This Kconfig file defines build-time configuration options for the MXS/i.MX LCDIF DRM drivers.

## Important APIs/Data Structures
It declares `DRM_MXS` as a bool grouping symbol, `DRM_MXSFB` for the i.MX LCDIF/eLCDIF LCD controller, and `DRM_IMX_LCDIF` for LCDIFv3. Both visible driver options are tristate and select common DRM helper features.

## Control Flow
Kconfig evaluation exposes driver prompts when dependencies are met. `DRM_MXSFB` depends on DRM, OF, COMMON_CLK, and either ARCH_MXS, ARCH_MXC, or COMPILE_TEST. `DRM_IMX_LCDIF` depends on DRM, OF, COMMON_CLK, and ARCH_MXC or COMPILE_TEST. Selecting either driver also selects `DRM_MXS`, `DRM_KMS_HELPER`, `DRM_GEM_DMA_HELPER`, `DRM_PANEL`, `DRM_PANEL_BRIDGE`, and `DRM_CLIENT_SELECTION`.

## Dependencies
The options depend on Linux DRM, Open Firmware device tree support, common clock framework, architecture symbols, and panel/bridge helper subsystems.

## Integration Points
The selected symbols drive `sources/linux/drivers/gpu/drm/mxsfb/Makefile`, choosing either the `mxsfb` or `imx-lcdif` module/object set. Help text documents module names and supported i.MX SoCs.

## Risks
Over-selection of helpers increases build dependencies. COMPILE_TEST broadens build coverage but can expose missing architecture-independent includes. The shared `DRM_MXS` grouping symbol is selected rather than user-visible.

## Test/Build Signals
Signals include `allyesconfig`/`allmodconfig` coverage, build success for `CONFIG_DRM_MXSFB=m/y` and `CONFIG_DRM_IMX_LCDIF=m/y`, and correct module names `mxsfb` and `imx-lcdif`.
