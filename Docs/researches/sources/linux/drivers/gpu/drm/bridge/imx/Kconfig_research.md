# Research: sources/linux/drivers/gpu/drm/bridge/imx/Kconfig

## Purpose

This Kconfig file defines build options for i.MX DRM bridge helpers and SoC-specific bridge drivers under `drivers/gpu/drm/bridge/imx`.

## Important APIs/Data Structures

- `DRM_IMX_LDB_HELPER` is a tristate helper symbol selected by i.MX LDB drivers.
- `DRM_IMX_LEGACY_BRIDGE` enables the legacy IPUv3 display-timings bridge and depends on `DRM_IMX`.
- `DRM_IMX8MP_DW_HDMI_BRIDGE`, `DRM_IMX8MP_HDMI_PAI`, and `DRM_IMX8MP_HDMI_PVI` control i.MX8MP HDMI TX, audio interface, and video interface support.
- `DRM_IMX8QM_LDB`, `DRM_IMX8QXP_LDB`, pixel combiner/link/PXL2DPI, and `DRM_IMX93_MIPI_DSI` define other i.MX display bridge pieces.
- The whole block is gated by `ARCH_MXC || COMPILE_TEST`.

## Control Flow

- Kconfig selection determines which objects the sibling Makefile builds.
- HDMI TX selects or implies supporting Synopsys DW HDMI, PAI/PVI, and PHY components.
- LDB drivers select the shared LDB helper and KMS helper support.
- Pixel-link and DSI symbols pull in their required SCU, clock, PHY, or Synopsys dependencies.

## Dependencies

- Core DRM symbols such as `DRM_IMX`, `DRM_DW_HDMI`, `DRM_DW_MIPI_DSI`, `DRM_KMS_HELPER`, and common Linux facilities like OF, COMMON_CLK, IMX_SCU, REGMAP, and GENERIC_PHY.
- The sibling Makefile maps each symbol to object files.

## Integration Points

- This file is included by higher-level DRM bridge Kconfig infrastructure.
- It controls whether the report's i.MX source files compile into the kernel or modules.
- `COMPILE_TEST` allows non-i.MX architectures to exercise build coverage.

## Risks

- Missing `select` or `depends on` entries can produce link failures or unusable drivers.
- `imply` does not force HDMI PAI/PVI support, so configurations can build HDMI TX without optional companion components.
- Helper symbols are hidden tristates; only selecting drivers should enable them.

## Test/Build Signals

- `allyesconfig`, `allmodconfig`, and targeted i.MX configs should ensure each symbol maps to its object dependencies.
- Compile-test builds validate the `ARCH_MXC || COMPILE_TEST` gate.
- Dependency checks should verify HDMI, LDB, and MIPI DSI drivers do not expose missing symbols when built as modules.
