# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/Kconfig

## Purpose
This Kconfig fragment defines build-time options for Synopsys DesignWare DisplayPort, HDMI, HDMI QP, HDMI audio/CEC companion modules, and MIPI DSI bridge libraries under the DRM bridge subsystem.

## Important APIs/Data Structures
- `DRM_DW_DP` selects display helper, DP helper, KMS helper, and MMIO regmap support.
- `DRM_DW_HDMI` selects HDMI/display helpers, KMS helper, MMIO regmap, and CEC core when notifier support is enabled.
- `DRM_DW_HDMI_AHB_AUDIO`, `DRM_DW_HDMI_I2S_AUDIO`, and `DRM_DW_HDMI_GP_AUDIO` expose selectable audio companion modules with ALSA or ASoC dependencies.
- `DRM_DW_HDMI_CEC` exposes the classic DW-HDMI CEC module.
- `DRM_DW_HDMI_QP` and `DRM_DW_HDMI_QP_CEC` cover the newer HDMI QP transmitter and its DRM HDMI CEC helper integration.
- `DRM_DW_MIPI_DSI` and `DRM_DW_MIPI_DSI2` cover MIPI DSI bridge libraries.

## Control Flow
There is no runtime control flow. The file controls which objects can be built and which helper subsystems are selected when a platform driver chooses one of these library symbols.

## Dependencies
Dependencies include DRM display helpers, HDMI and DP helper libraries, DRM KMS helpers, `REGMAP_MMIO`, `SND`, `SND_SOC`, HDMI codec support, `CEC_CORE`, `CEC_NOTIFIER`, `DRM_MIPI_DSI`, and `DRM_PANEL_BRIDGE`.

## Integration Points
Platform-specific bridge drivers select or depend on these symbols to link against shared Synopsys bridge libraries. The companion audio and CEC options must align with the corresponding parent HDMI library and sound/CEC stack configuration.

## Risks
Incorrect dependency/select relationships can produce link failures or hidden feature loss. Audio modules split between ALSA PCM and ASoC HDMI codec paths, so enabling the wrong option for a platform may compile but not expose the expected sound interface. QP CEC is a bool tied to `DRM_DW_HDMI_QP`, unlike the classic CEC tristate, which affects module composition.

## Test/Build Signals
Build signals are Kconfig resolution and object inclusion under different combinations of DRM, sound, CEC, and platform driver configs. Useful checks include allmodconfig-style builds and platform defconfigs that exercise each Synopsys bridge family.
