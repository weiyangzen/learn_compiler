# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_hdmi_common.c

## Purpose
Provides shared MediaTek HDMI infrastructure used by v1 and v2 drivers: common state allocation, DT parsing, clock lookup, DDC/CEC/downstream bridge discovery, audio codec registration, mode copy, ELD, plugged callback storage, and HDMI audio N/CTS calculation.

## Important APIs/Data Structures
Exports `mtk_hdmi_get_ncts()`, `mtk_hdmi_audio_params()`, `mtk_hdmi_audio_get_eld()`, `mtk_hdmi_audio_set_plugged_cb()`, `mtk_hdmi_bridge_mode_fixup()`, `mtk_hdmi_bridge_mode_set()`, and `mtk_hdmi_common_probe()`. The local `hdmi_acr_n` table encodes recommended HDMI N values for common TMDS clocks.

## Control Flow
`mtk_hdmi_common_probe()` reads match data, allocates `struct mtk_hdmi` through `devm_drm_bridge_alloc()`, allocates clock slots, parses DT resources, gets the HDMI PHY, registers an HDMI codec platform device, fills bridge metadata/ops/flags, and adds the bridge. DT parsing gets clocks, IRQ, regmap, remote connector or bridge, DDC I2C adapter, and optional CEC/syscon state.

## Dependencies
Uses DRM bridge and EDID helpers, HDMI codec data structures, I2C adapter lookup, syscon regmap, platform devices, PHY, clocks, and Open Firmware graph/phandle parsing.

## Integration Points
This file is the shared contract between `mtk_hdmi.c` and `mtk_hdmi_v2.c`. Version-specific files provide bridge and codec ops through `mtk_hdmi_ver_conf`; common code installs those callbacks and creates the audio codec child.

## Risks
DDC is mandatory in the connector path, while CEC is optional only for common code; v1 later requires it. Device references are held by devm cleanup actions, so probe errors must preserve that ownership. `mtk_hdmi_audio_get_eld()` assumes `curr_conn` is valid when enabled.

## Test/Build Signals
Build signal is successful namespace exports under `DRM_MTK_HDMI`. Runtime validation includes bridge registration, codec child registration, DDC adapter discovery, and correct N/CTS values for supported sample rates and TMDS clocks.
