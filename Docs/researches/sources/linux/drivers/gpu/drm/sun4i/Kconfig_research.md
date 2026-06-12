# Research: sources/linux/drivers/gpu/drm/sun4i/Kconfig

## Purpose
This Kconfig file declares DRM support for Allwinner display engines and their optional output or processing blocks: HDMI, HDMI CEC, the legacy backend, A31/A64 DSI, DesignWare HDMI, DE2 mixer, and TCON TOP.

## Important APIs/Data Structures
The root symbol is `DRM_SUN4I`, which depends on DRM, common clocks, and either SUNXI architecture or compile-test coverage. It selects DRM client setup, DMA GEM helpers, KMS helpers, panel support, regmap MMIO, and videomode helpers. Optional symbols include `DRM_SUN4I_HDMI`, `DRM_SUN4I_HDMI_CEC`, `DRM_SUN4I_BACKEND`, `DRM_SUN6I_DSI`, `DRM_SUN8I_DW_HDMI`, `DRM_SUN8I_MIXER`, and `DRM_SUN8I_TCON_TOP`.

## Control Flow
Enabling `DRM_SUN4I` builds the common DRM core, TCON, TV, and DRC pieces. Optional choices add HDMI, backend/frontend, DSI, DE2 mixer, and TCON TOP objects through the Makefile. Defaults select common optional blocks when the root driver is enabled.

## Dependencies
The symbols depend on DRM/KMS, clocks, ARM or compile-test for several legacy blocks, CEC core for HDMI CEC, DesignWare HDMI/DSI bridge helpers for those controllers, reset controller support for DSI, and the SUN6I D-PHY driver.

## Integration Points
These options decide which device-tree compatible nodes can bind successfully in the sun4i DRM pipeline. `DRM_SUN4I_BACKEND` also controls whether the frontend object is built alongside the backend path.

## Risks
Pipeline components are split across many symbols; a device tree can describe components that are skipped if the matching Kconfig option is disabled. Several optional symbols default to `DRM_SUN4I`, so broad builds may include more display blocks than a specific board needs.

## Test/Build Signals
Build coverage should include the root driver with backend, HDMI, DSI, DW HDMI, mixer, and TCON TOP combinations. Runtime probe health depends on all components in `allwinner,pipelines` having enabled matching drivers.
