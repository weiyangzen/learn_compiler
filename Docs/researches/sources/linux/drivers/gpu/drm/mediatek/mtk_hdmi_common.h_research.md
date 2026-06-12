# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_hdmi_common.h

## Purpose
Defines the shared MediaTek HDMI data model, audio enums, version configuration structures, and common helper prototypes used by both HDMI generations.

## Important APIs/Data Structures
`struct hdmi_audio_param` stores codec type, sample size, input transport, I2S format, MCLK ratio, channel type, and copied `hdmi_codec_params`. `enum hdmi_hpd_state` distinguishes unplugged, cable-only, and powered-sink states. `struct mtk_hdmi_ver_conf` provides version-specific bridge funcs, codec ops, clock names, and interlace policy. `struct mtk_hdmi_conf` adds SoC policy. `struct mtk_hdmi` is the shared runtime object containing bridge, connector, PHY, DDC, clocks, mode, regmaps, audio state, HPD state, codec callback, and lock.

## Control Flow
The header itself has no executable flow. Its inline `hdmi_ctx_from_bridge()` converts a DRM bridge to the owning `struct mtk_hdmi`, which all bridge callbacks use before programming hardware.

## Dependencies
Includes DRM atomic/bridge/CRTC/EDID headers, Linux clk/device/HDMI/I2C/syscon/mutex/PHY/platform headers, and sound `hdmi-codec.h`.

## Integration Points
Version drivers populate `mtk_hdmi_conf` match data and call `mtk_hdmi_common_probe()`. Audio callbacks share parameter parsing and plugged callback helpers through these declarations.

## Risks
Because `struct mtk_hdmi` is shared by v1 and v2, fields such as `cec_dev`, `sys_regmap`, and `hpd` are only meaningful for certain versions. Callers must obey those version-specific invariants.

## Test/Build Signals
Build success confirms all HDMI implementation files agree on the common structure layout and exported helper signatures. Runtime signals come from both v1 and v2 drivers using the same bridge state without type mismatch.
