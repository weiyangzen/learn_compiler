# Research: sources/linux/drivers/gpu/drm/rockchip/inno_hdmi-rockchip.c

## Purpose
This file is the Rockchip wrapper for the Innosilicon HDMI bridge on RK3036/RK3128-class SoCs. It creates the DRM encoder and bridge connector, supplies PHY configuration tables, and handles RK3036 sync-polarity GRF programming.

## Important APIs/data structures
`struct rockchip_inno_hdmi` stores the Inno HDMI base object, device pointer, optional GRF regmap, and Rockchip encoder. The file defines RK3036 and RK3128 `struct inno_hdmi_phy_config` tables, platform ops/data for each variant, and `inno_hdmi_driver`.

## Control flow
Probe adds a component. Bind allocates wrapper state, obtains matched Inno HDMI platform data, optionally gets the RK3036 GRF regmap, initializes a DRM encoder after possible CRTC discovery, attaches encoder helper callbacks, calls `inno_hdmi_bind()`, creates a bridge connector, and attaches it. The RK3036 enable callback writes HSYNC/VSYNC polarity bits to GRF based on the selected display mode.

## Dependencies
The file depends on `drm/bridge/inno_hdmi.h`, DRM bridge connector and OF helpers, syscon regmap, platform device support, and Rockchip encoder state. RK3036-specific GRF writes use `FIELD_PREP_WM16`.

## Integration points
`rockchip_drm_drv.c` conditionally registers `inno_hdmi_driver`. The Inno HDMI core handles HDMI protocol behavior using the platform data defined here. Encoder atomic check sets Rockchip CRTC output mode to `ROCKCHIP_OUT_MODE_P888` and connector type to HDMI-A.

## Risks
Only RK3036 has the GRF polarity callback; other SoCs rely on the generic bridge configuration. Possible CRTC discovery failure defers probing. The unused local `inno_hdmi_connector_state` definition suggests historical or future connector state work but has no control-flow impact here.

## Test/build signals
Build requires `ROCKCHIP_INNO_HDMI` and the Inno HDMI bridge helper. Runtime signals include successful component bind, valid connector creation, EDID/HPD behavior provided by the Inno core, and correct sync polarity on RK3036 displays.
