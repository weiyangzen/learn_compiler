# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_hdmi_enc.c

## Purpose
This file implements the legacy Allwinner A10/A10s/A31 HDMI encoder component. It owns the DRM TMDS encoder, HDMI connector, HPD polling, EDID/DDC selection, AVI infoframe writes, optional CEC pin adapter, and the register bring-up sequence for the integrated HDMI block.

## Important APIs/Data Structures
- `struct sun4i_hdmi` is the driver state shared with the DDC and TMDS clock helpers.
- `struct sun4i_hdmi_variant` supplies SoC-specific pad, PLL, DDC bitfield, FIFO, reset, and clock quirks.
- `sun4i_hdmi_enable()` and `sun4i_hdmi_disable()` program video timings, TMDS/mod clocks, packet control, and HDMI/DVI mode.
- `sun4i_hdmi_get_modes()` reads EDID from an external `ddc-i2c-bus` when present, otherwise the internal HDMI DDC adapter.
- Component hooks `sun4i_hdmi_bind()` and `sun4i_hdmi_unbind()` wire the block into the DRM device.

## Control Flow
Probe registers a component. Bind maps registers, applies optional reset, enables bus/mod clocks, creates regmap, registers the TMDS clock, initializes DDC/I2C, creates the DRM encoder and HDMI connector, optionally allocates/registers CEC, and attaches the connector. Atomic enable sets clock rates from connector HDMI state, writes mode timing registers, enables TMDS, updates infoframes, configures packet slots, and enables video output.

## Dependencies
The file depends on Linux component, clk, reset, regmap, i2c, OF graph, and CEC pin APIs plus DRM atomic, connector HDMI, EDID, simple encoder, and probe-helper APIs.

## Integration Points
It calls `sun4i_tmds_create()` and `sun4i_hdmi_i2c_create()`, uses `drm_of_find_possible_crtcs()` to bind to a TCON CRTC, and exposes compatibles for `sun4i-a10`, `sun5i-a10s`, and `sun6i-a31` HDMI controllers.

## Risks
Several pad and PLL initialization values are SoC-specific magic constants, and infoframe support is incomplete for clearing AVI and HDMI vendor infoframes. HPD is polling-only, so hotplug latency depends on DRM polling. Clock validation relies on `clk_round_rate()` being within HDMI tolerance and caps modes at 165 MHz.

## Test/Build Signals
Build coverage should include `CONFIG_DRM_SUN4I_HDMI` and optional CEC. Runtime signals are EDID reads over DDC, connector hotplug polling, valid TMDS clock rounding, visible HDMI output, and clean bind/unbind without leaked I2C or CEC adapters.
