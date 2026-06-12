# Research: sources/linux/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c

## Purpose
This file adapts the Synopsys DesignWare HDMI bridge to multiple Rockchip SoCs. It handles GRF VOP muxing, reference/PHY clocks, regulators, optional external HDMI PHY, SoC-specific HPD quirks, mode validation, encoder state translation, and component lifecycle.

## Important APIs/data structures
`struct rockchip_hdmi` stores device resources, GRF regmap, Rockchip encoder, chip/platform data, clocks, optional PHY, and the DW HDMI instance. `struct rockchip_hdmi_chip_data` records SoC-specific GRF mux register/value and maximum TMDS clock. Static DW HDMI data tables provide MPLL, current control, and PHY configurations for integrated PHY variants.

## Control flow
Probe adds a component. Bind clones matched DW HDMI platform data, parses DT resources, enables regulators, gets optional PHY/HDMI PHY clock, initializes SoC-specific GRF settings, creates a DRM encoder, and calls `dw_hdmi_bind()`. Mode validation enforces chip max TMDS clock and checks whether reference or PHY clocks can round to the requested pixel clock. Encoder mode set programs the reference clock; encoder enable writes the active VOP mux when the SoC has one. Unbind delegates to DW HDMI and cleans up the encoder.

## Dependencies
The file depends on `drm/bridge/dw_hdmi.h`, DRM simple encoder/OF helpers, syscon regmap, clocks, regulators, optional PHY framework, and Rockchip encoder state. SoC-specific HPD callbacks reuse DW HDMI PHY helper functions.

## Integration points
`rockchip_drm_drv.c` registers `dw_hdmi_rockchip_pltfm_driver` when enabled. The DW HDMI bridge core handles HDMI protocol details, while this wrapper supplies platform data and encoder state. The Rockchip CRTC uses `ROCKCHIP_OUT_MODE_AAAA` and HDMI-A connector type from atomic check.

## Risks
Clock validation uses a tight one-per-thousand tolerance; valid display modes can be rejected if clock providers cannot round closely enough. GRF mux programming depends on endpoint IDs and optional GRF clock availability. SoC-specific HPD voltage/pin control for RK3228/RK3328/RK3568 must match board wiring. `drm_simple_encoder_init()` return is not checked in bind.

## Test/build signals
Build requires `ROCKCHIP_DW_HDMI` and DW HDMI helpers. Runtime signals include successful regulator and clock acquisition, accepted modes within max TMDS limits, stable HPD/DDC behavior on SoCs with quirks, correct VOP-to-HDMI mux selection, and resume calling `dw_hdmi_resume()`.
