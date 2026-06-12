# Research: sources/linux/drivers/gpu/drm/ingenic/ingenic-dw-hdmi.c

## Purpose
`ingenic-dw-hdmi.c` adapts the shared Synopsys DW HDMI bridge to the Ingenic JZ4780 HDMI hardware. It supplies HDMI PHY/MPLL/current tables, a mode-valid callback, probe/cleanup glue, and platform-driver registration.

## Important APIs/Data Structures
Static tables `ingenic_mpll_cfg`, `ingenic_cur_ctr`, and `ingenic_phy_config` configure the DW HDMI core. `ingenic_dw_hdmi_plat_data` passes those tables and `ingenic_dw_hdmi_mode_valid()` to `dw_hdmi_probe()`. Probe and cleanup are handled by `ingenic_dw_hdmi_probe()` and `ingenic_dw_hdmi_cleanup()`.

## Control Flow
Probe calls `dw_hdmi_probe()` with platform data and stores a devm cleanup action that invokes `dw_hdmi_remove()`. Mode validation accepts modes with pixel clocks from 13.5 MHz through 216 MHz. The module registers a platform driver matching `ingenic,jz4780-dw-hdmi`.

## Dependencies
The file depends on `drm/bridge/dw_hdmi.h`, DRM mode definitions, platform-device APIs, and devm action cleanup. Kconfig restricts it to `DRM_INGENIC_DW_HDMI` and `MACH_JZ4780`.

## Integration Points
This adapter supplies the hardware-specific data needed by the generic DW HDMI bridge. In a full Ingenic display pipeline, the HDMI bridge can be discovered by the core Ingenic DRM driver as a downstream bridge/panel endpoint.

## Risks
The mode limit is capped at 216 MHz by available configuration tables. Probe has minimal local validation and relies on the generic DW HDMI core for resource discovery and bridge registration. If platform data tables do not match board PHY requirements, modes may validate but fail signal integrity.

## Test/Build Signals
Build requires `CONFIG_DRM_INGENIC_DW_HDMI` and DW HDMI support. Runtime signals include successful probe for `ingenic,jz4780-dw-hdmi`, no cleanup leaks on probe failure, accepted HDMI modes in the 13.5-216 MHz range, and correct bridge availability to the Ingenic DRM core.
