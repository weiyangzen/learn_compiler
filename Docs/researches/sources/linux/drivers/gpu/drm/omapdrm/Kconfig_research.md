# Research: sources/linux/drivers/gpu/drm/omapdrm/Kconfig

## Purpose
Defines Kconfig options for the OMAP DRM driver, DSS integration, DSI, HDMI audio, and debug features.

## Important APIs and Data Structures
- Kconfig symbols/options: `CONFIG_DYNAMIC_DEBUG`, `DRM_OMAP`, `OMAP2_DSS_DEBUG`, `OMAP2_DSS_DEBUGFS`, `OMAP2_DSS_COLLECT_IRQ_STATS`, `OMAP2_DSS_DPI`, `OMAP2_DSS_VENC`, `OMAP2_DSS_HDMI_COMMON`, `OMAP4_DSS_HDMI`, `OMAP4_DSS_HDMI_CEC`, `OMAP5_DSS_HDMI`, `OMAP2_DSS_SDI`, and 3 more.
- Data shape is dependency/select/default metadata that controls driver visibility and object compilation.

## Control Flow
- The file contributes configuration prompts and dependency expressions; enabling the symbols controls whether the related DRM code is compiled.
- Symbols visible in this file include `CONFIG_DYNAMIC_DEBUG`, `DRM_OMAP`, `OMAP2_DSS_DEBUG`, `OMAP2_DSS_DEBUGFS`, `OMAP2_DSS_COLLECT_IRQ_STATS`, `OMAP2_DSS_DPI`, `OMAP2_DSS_VENC`, `OMAP2_DSS_HDMI_COMMON`, `OMAP4_DSS_HDMI`, `OMAP4_DSS_HDMI_CEC`, and 5 more.

## Dependencies
- Configuration symbols visible here: `CONFIG_DYNAMIC_DEBUG`, `DRM_OMAP`, `OMAP2_DSS_DEBUG`, `OMAP2_DSS_DEBUGFS`, `OMAP2_DSS_COLLECT_IRQ_STATS`, `OMAP2_DSS_DPI`, `OMAP2_DSS_VENC`, `OMAP2_DSS_HDMI_COMMON`, `OMAP4_DSS_HDMI`, `OMAP4_DSS_HDMI_CEC`, and 5 more.
- Depends on DRM/OMAP display-subsystem device registration and OF graph/component helpers visible in this file.

## Integration Points
- Integrates with OMAP DRM and DSS display pipelines by connecting Kconfig/build selections to DSS device registration and OF topology discovery.
- Component-list helpers bridge device-tree graph endpoints into DRM component binding.

## Risks
- OMAP DSS registration relies on OF graph topology and list lifetime; missed unregister paths or endpoint mismatches can break component binding.
- Kconfig/build option changes can silently drop display-interface objects needed by specific boards.

## Test and Build Signals
- Build signal is successful configuration resolution with the declared dependencies and selected symbols.
- Runtime signal depends on the selected driver probing only when its platform/device dependencies are present.
