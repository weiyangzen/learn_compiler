# Research: sources/linux/drivers/gpu/drm/rockchip/dw-mipi-dsi2-rockchip.c

## Purpose
This file adapts the newer Synopsys DesignWare MIPI DSI2 host to Rockchip SoCs such as RK3576 and RK3588. It supplies DSI2 PHY callbacks, GRF field programming, encoder state translation, component binding, and platform probe/remove glue.

## Important APIs/data structures
`struct dw_mipi_dsi2_rockchip` holds the device, Rockchip encoder, host regmap, GRF regmap, optional DCPHY, MIPI DPHY options, lane Mbps, pixel format, DesignWare DSI2 object, platform data, and chip data. `struct dsigrf_reg` describes a GRF field offset and bit range, and `enum grf_reg_fields` indexes fields like `IPI_COLOR_DEPTH`. `struct rockchip_dw_dsi2_chip_data` maps resource base addresses to GRF field tables and maximum per-lane bit rate.

## Control flow
Probe maps the DSI2 registers into a regmap, matches chip data by MMIO base, acquires GRF and optional DCPHY, fills DesignWare DSI2 platform data, and calls `dw_mipi_dsi2_probe()`. Host attach adds the DRM component; bind creates the encoder, stores the CRTC endpoint ID, and binds the DesignWare DSI2 core. Lane-rate calculation derives per-lane bandwidth from mode clock, bpp, lane count, and burst-mode overhead; it also builds PHY timing defaults. Atomic enable writes GRF IPI color depth based on the negotiated MIPI DSI pixel format, and atomic check sets Rockchip CRTC output mode, bus format, bus flags, output type, and default color space.

## Dependencies
The file depends on `drm/bridge/dw_mipi_dsi2.h`, DRM MIPI DSI helpers, media bus format definitions, V4L2 color space constants, regmap/syscon, PHY framework, and Rockchip DRM encoder state. It uses `phy_mipi_dphy_get_default_config()` for DPHY timing when a PHY is present.

## Integration points
`dw_mipi_dsi2_rockchip_driver` is conditionally registered by the Rockchip DRM core. The DesignWare DSI2 core calls the platform PHY and host ops. The Rockchip CRTC consumes the output mode and bus metadata written in encoder atomic check.

## Risks
`grf_field_write()` assumes `cdata->grf_regs` contains the indexed field; missing or invalid tables would produce bad GRF writes. Lane-rate bounds use `max_bit_rate_per_lane` in kilobit-style units and must match the SoC data. The atomic enable path depends on `dsi2->format` having been set by lane-rate calculation before encoder enable. Unsupported formats trigger warnings and `-EINVAL`.

## Test/build signals
Build requires `ROCKCHIP_DW_MIPI_DSI2` and the DSI2 bridge helper. Runtime signals include successful DSI panel attach, correct GRF IPI color-depth writes, lane-rate calculation below SoC maximum, PHY power on/off success, and correct bus format propagation into Rockchip CRTC state.
