# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_hdmi_v2.c

## Purpose
Implements the newer MediaTek HDMI v2 bridge, HPD/PORD interrupt handling, HDMI 2.0 features, audio codec callbacks, infoframe programming, runtime PM, and debugfs ABIST support for MT8188/MT8195.

## Important APIs/Data Structures
Uses shared `struct mtk_hdmi`. Local clock IDs cover HDCP, HDCP 24 MHz, VPP split HDMI, and APB bus clocks. `mtk_v2_hdmi_bridge_funcs` includes DRM bridge HPD, EDID, HDMI infoframe, TMDS rate validation, and debugfs callbacks. `mtk_hdmi_v2_audio_codec_ops` implements the HDMI codec interface.

## Control Flow
Probe populates HDMI subdevices, calls common probe, disables/clears interrupts, requests a threaded IRQ disabled by default, and enables runtime PM. Bridge attach powers the controller, enables HPD/PORD debouncing and IRQs, samples initial HPD state, then powers down. Pre-enable resumes runtime PM, enables clocks, resets if needed, stores connector state, programs mode/audio/video state, configures PHY rate, and powers PHY. Enable updates DRM HDMI infoframes and unmutes video; disable sends AV mute and mutes video/audio; post-disable powers PHY/controller off and notifies audio disconnect.

## Dependencies
Depends on DRM HDMI state/infoframe/SCDC helpers, regmap, runtime PM, threaded IRQs, PHY, debugfs, HDMI codec, and common MediaTek HDMI helpers.

## Integration Points
Uses `mtk_hdmi_common_probe()` for shared bridge/audio setup and the v2 DDC child for EDID/SCDC. DRM HDMI bridge ops integrate with connector HDMI properties and automatic infoframe update.

## Risks
HPD has three states, and audio plugged callbacks should only report fully powered sinks. Clock/runtime PM reference balancing is critical across attach, HPD enable, pre-enable, suspend, and remove. HDMI 2.0 scrambling and YUV420 depend on connector state and SCDC support.

## Test/Build Signals
Build requires `DRM_MTK_HDMI` namespace exports and v2 register definitions. Runtime signals include working HPD IRQ debounce, EDID read, modes up to 594 MHz, successful infoframe updates, audio codec startup, and optional `hdmi_abist` debugfs behavior.
