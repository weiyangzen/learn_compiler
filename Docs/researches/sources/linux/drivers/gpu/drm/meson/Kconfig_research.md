# Research: sources/linux/drivers/gpu/drm/meson/Kconfig

## Purpose
`Kconfig` defines the build-time configuration switches for the Amlogic Meson DRM driver and optional Synopsys HDMI and MIPI DSI bridge/controller support.

## Important APIs/Data Structures
The main symbol is `DRM_MESON`, a tristate option gated by DRM, OF, ARM/ARM64/COMPILE_TEST, and ARCH_MESON/COMPILE_TEST. It selects DRM helpers, GEM DMA helpers, display connector support, videomode helpers, MMIO regmap, Meson canvas support, and conditional CEC core support.
Optional symbols are `DRM_MESON_DW_HDMI` for Synopsys HDMI and `DRM_MESON_DW_MIPI_DSI` for Synopsys MIPI DSI. Both depend on `DRM_MESON` and default to yes when the main driver is enabled.

## Control Flow
There is no runtime control flow. During kernel configuration, enabling `DRM_MESON` pulls in required helper subsystems; enabling the HDMI/DSI child options controls whether the corresponding object files are built by the Makefile.

## Dependencies
The configuration depends on DRM core, OF, Meson architecture or compile testing, and display helper subsystems. HDMI support selects `DRM_DW_HDMI` and implies I2S audio support. DSI support selects `DRM_DW_MIPI_DSI` and `GENERIC_PHY_MIPI_DPHY`.

## Integration Points
These symbols drive `drivers/gpu/drm/meson/Makefile`, control which Meson display drivers are available, and ensure the common DRM/bridge/GEM/canvas dependencies are enabled.

## Risks
Because HDMI and DSI default to enabled with `DRM_MESON`, missing dependencies in less common build combinations can surface as compile-test failures. Conditional `CEC_CORE` selection only happens with `CEC_NOTIFIER`, so CEC-related features depend on broader config state.

## Test/Build Signals
Useful signals are successful `allyesconfig`, `allmodconfig`, and `COMPILE_TEST` builds for ARM/ARM64 and non-Meson platforms. Config tests should verify that enabling/disabling HDMI or DSI changes only the intended objects while the core Meson DRM driver still builds.
