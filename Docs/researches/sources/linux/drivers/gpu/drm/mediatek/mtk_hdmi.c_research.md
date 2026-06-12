# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_hdmi.c

## Purpose
Implements the first-generation MediaTek HDMI bridge and HDMI codec integration for MT2701/MT8167/MT8173-style hardware.

## Important APIs/Data Structures
Uses common `struct mtk_hdmi` from `mtk_hdmi_common.h`. Local clock IDs cover pixel, PLL, audio BCLK, and SPDIF clocks. The bridge callbacks implement mode validation, attach, detect, EDID read, atomic pre-enable/enable/disable/post-disable, and mode setting. Codec callbacks implement startup, shutdown, params, mute, ELD, and plugged callback.

## Control Flow
Probe delegates shared allocation and DT parsing to `mtk_hdmi_common_probe()`, requires CEC for HPD on v1, and enables audio clocks. Pre-enable makes protected/system registers writable and enables HDMI 1.4 behavior. Atomic enable obtains the active connector, programs the mode, enables clocks/PHY, sends infoframes, and marks enabled. Disable powers down PHY and pixel/PLL clocks; post-disable restores register access state. Audio startup enables packets, params reprogram N/CTS and channel status, and shutdown disables packets.

## Dependencies
Depends on ARM SMCCC for secure register authorization, regmap, CEC helper functions, common HDMI library helpers, DRM bridge/EDID/infoframe APIs, PHY, clk, and the HDMI codec framework.

## Integration Points
Uses `mtk_hdmi_common_probe()` for shared state and registers as a DRM bridge with DDC and optional downstream bridge support. HPD is delivered through the MediaTek CEC block. Audio integration is via a child `hdmi-codec` platform device.

## Risks
Register access depends on secure firmware or the `tz_disabled` path. HPD requires CEC, so missing CEC blocks make v1 probe fail. Mode limits differ per SoC configuration, and audio code accepts a narrower SPDIF/I2S rate set.

## Test/Build Signals
Build requires `DRM_MTK_HDMI` exports plus v1 register definitions. Runtime signals include successful common probe, audio clock enable, EDID read over DDC, CEC HPD notifications, and modes within 27 to 297 MHz or configured SoC limits.
