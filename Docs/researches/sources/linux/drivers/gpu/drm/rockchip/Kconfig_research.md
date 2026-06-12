# Research: sources/linux/drivers/gpu/drm/rockchip/Kconfig

## Purpose
This file defines the Rockchip DRM Kconfig menu. It controls whether the core Rockchip DRM driver and optional display output blocks are built, and selects shared DRM bridge/helper dependencies required by those blocks.

## Important APIs/data structures
The central symbol is `DRM_ROCKCHIP`, a tristate gated by DRM, Rockchip architecture or compile testing, OF, and compatible IOMMU conditions. Feature symbols include `ROCKCHIP_VOP`, `ROCKCHIP_VOP2`, `ROCKCHIP_ANALOGIX_DP`, `ROCKCHIP_CDN_DP`, `ROCKCHIP_DW_DP`, `ROCKCHIP_DW_HDMI`, `ROCKCHIP_DW_HDMI_QP`, `ROCKCHIP_DW_MIPI_DSI`, `ROCKCHIP_DW_MIPI_DSI2`, `ROCKCHIP_INNO_HDMI`, `ROCKCHIP_LVDS`, `ROCKCHIP_RGB`, and `ROCKCHIP_RK3066_HDMI`.

## Control flow
Kconfig has declarative flow: enabling `DRM_ROCKCHIP` opens the submenu, and selecting individual symbols controls compilation through the Rockchip Makefile. Several symbols select external bridge libraries, helper libraries, PHY support, panel support, or audio codec support.

## Dependencies
Dependencies include core DRM, OF, optional Rockchip IOMMU, EXTCON for Cadence DP, PINCTRL for LVDS/RGB, and bridge helpers such as Analogix DP, Synopsys DW DP/HDMI/MIPI DSI, Innosilicon HDMI, and HDMI/DP display helpers.

## Integration points
These symbols feed directly into `sources/linux/drivers/gpu/drm/rockchip/Makefile` and into conditional registration in `rockchip_drm_drv.c`. They also ensure that bridge libraries are available before Rockchip-specific wrapper files are compiled.

## Risks
Incorrect `select` usage can produce link failures or invalid build combinations. Some feature symbols are `bool`, so built-in/module interactions matter, especially `ROCKCHIP_CDN_DP` with EXTCON and `DRM_ROCKCHIP=m`. Enabling a bridge wrapper without the matching device tree and runtime resources will still build but can probe-defer or fail at runtime.

## Test/build signals
Useful build signals are `allyesconfig`, `allmodconfig`, and targeted configs toggling each feature symbol. Runtime signals include successful platform driver registration for enabled blocks and absence of unresolved symbol/link errors when bridge helpers are selected through Kconfig.
