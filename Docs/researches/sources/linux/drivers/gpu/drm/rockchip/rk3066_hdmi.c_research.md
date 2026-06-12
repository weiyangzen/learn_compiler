# Research: sources/linux/drivers/gpu/drm/rockchip/rk3066_hdmi.c

## Purpose
This file implements the native RK3066 HDMI bridge driver. It programs HDMI video timing, PHY values, power modes, DDC/EDID I2C emulation, infoframes, hotplug interrupts, Rockchip VOP muxing, and DRM bridge/encoder integration.

## Important APIs/data structures
`struct rk3066_hdmi` stores device, DRM, GRF, IRQ, clock, MMIO, DRM bridge/connector/encoder, DDC I2C adapter state, TMDS clock, and HDMI data fields. `struct rk3066_hdmi_i2c` implements DDC transfer state with mutex and completion. `struct hdmi_data_info` caches VIC, output format, and colorimetry. Main operations include bridge atomic enable/disable, detect, EDID read, mode validation, infoframe writes, IRQ handlers, and I2C algorithm callbacks.

## Control flow
Bind maps registers, requests IRQ, enables `hclk`, gets GRF, initializes internal clock divider and power/interrupt masks, registers the bridge/encoder/connector, and requests a threaded IRQ. Atomic enable chooses VOP mux through GRF and calls `rk3066_hdmi_setup()`. Setup derives VIC/colorimetry, mutes output, enters power mode B, programs RGB input/output and external timing registers, sets HDMI/DVI mode and AVI infoframes, configures PHY based on TMDS clock, enters power mode E, reinitializes DDC timing, and unmutes video. DDC reads use write messages to set EDID segment/word address, then wait for EDID interrupt completion before reading the FIFO.

## Dependencies
The file depends on DRM bridge, HDMI helper/state helper, EDID/DDC helpers, Rockchip DRM encoder state, clocks, MMIO, syscon GRF regmap, I2C core, IRQ handling, and register definitions from `rk3066_hdmi.h`.

## Integration points
`rockchip_drm_drv.c` conditionally registers `rk3066_hdmi_driver`. The bridge connector exposes HPD, EDID, HDMI infoframe, and mode validation to DRM. The encoder atomic check tells the Rockchip CRTC to output P888 HDMI-A. DDC is exposed through `bridge->ddc` using the file's custom I2C adapter.

## Risks
PHY programming uses magic values for undocumented registers. Mode validation accepts only CEA modes with VIC greater than one, rejecting non-CEA or VIC 1 modes. DDC hardware is read-oriented and the I2C implementation assumes writes are EDID offset/segment setup. A duplicate `IS_ERR(hdmi->bridge.ddc)` check is present after adapter creation. Power-mode sequencing is timing-sensitive.

## Test/build signals
Build requires `ROCKCHIP_RK3066_HDMI`. Runtime signals include successful CEA mode display, HPD interrupt-driven connector changes, EDID reads through the custom DDC adapter, AVI infoframe writes for HDMI sinks, correct VOP mux selection, and stable disable back to low power mode.
