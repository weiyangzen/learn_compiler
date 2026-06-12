# Research: sources/linux/drivers/gpu/drm/exynos/Kconfig

## Purpose
`Kconfig` defines the Samsung Exynos DRM driver configuration menu, dependencies, and feature selections for CRTC, encoder/bridge, HDMI, MIC, and IPP-related subdrivers.

## Important APIs/Data Structures
The main symbol is `DRM_EXYNOS`, a tristate depending on OF, DRM, COMMON_CLK, supported Samsung architectures or COMPILE_TEST, and MMU. Subsymbols include `DRM_EXYNOS_FIMD`, `DRM_EXYNOS5433_DECON`, `DRM_EXYNOS7_DECON`, `DRM_EXYNOS_MIXER`, `DRM_EXYNOS_VIDI`, `DRM_EXYNOS_DPI`, `DRM_EXYNOS_DSI`, `DRM_EXYNOS_DP`, `DRM_EXYNOS_HDMI`, `DRM_EXYNOS_MIC`, `DRM_EXYNOS_G2D`, `DRM_EXYNOS_IPP`, `DRM_EXYNOS_FIMC`, `DRM_EXYNOS_ROTATOR`, `DRM_EXYNOS_SCALER`, and `DRM_EXYNOS_GSC`.

## Control Flow
Kconfig has declarative selection flow. Enabling `DRM_EXYNOS` opens the subdriver menu. Individual options gate source objects through the Makefile and select helper subsystems such as KMS helpers, panels, MIPI DSI, Analogix DP, DP helpers, CEC, and IPP.

## Dependencies
It depends on DRM core, OF, common clock, architecture symbols, and optional helper subsystems selected by features. Some options depend on particular CRTCs.

## Integration Points
The symbols directly control `drivers/gpu/drm/exynos/Makefile` object inclusion, including the listed DECON and DP source files.

## Risks
Incorrect dependencies can expose impossible build combinations or hide valid hardware support. Several encoder options depend on particular CRTC options, so changing dependencies can affect display pipeline composition.

## Test/Build Signals
Use `allyesconfig`, Exynos defconfig-style builds, and `COMPILE_TEST` builds to confirm symbol combinations. Expected module name is `exynosdrm` when built as a module.
