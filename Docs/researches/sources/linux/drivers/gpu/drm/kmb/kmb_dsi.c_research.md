# Research: sources/linux/drivers/gpu/drm/kmb/kmb_dsi.c

## Purpose
This file implements Keem Bay MIPI DSI host, DRM encoder/bridge attachment, MIPI TX frame-generator setup, DPHY PLL/test-interface programming, mode setting, MMIO mapping, and MIPI clock setup.

## Important APIs/Data Structures
Global pointers track the singleton `mipi_dsi_host`, `mipi_dsi_device`, and attached bridge. Static config objects describe default 1080p RGB888 frame sections and DSI blanking behavior. PLL and DPHY tables map lane rates to VCO and HS frequency settings. Public APIs include `kmb_dsi_host_bridge_init`, `kmb_dsi_init`, `kmb_dsi_encoder_init`, `kmb_dsi_mode_set`, `kmb_dsi_map_mmio`, `kmb_dsi_clk_init`, and `kmb_dsi_host_unregister`.

## Control Flow
Host/bridge init walks the OF graph, allocates/registers a DSI host, finds the downstream bridge, and may return `-EPROBE_DEFER`. Mode set copies DRM mode geometry/timing into frame config, computes lane data rate from total pixels, refresh, bpp, and active lanes, falls back to two lanes for low data rates, initializes the MIPI controller and DPHY, then connects LCD output to MIPI through syscon writes. Encoder init creates a simple DSI encoder, attaches the bridge without a connector, creates a bridge connector, and attaches it. Clock init obtains and sets MIPI clocks, then enables them.

## Dependencies
It depends on DRM bridge, bridge connector, MIPI DSI host APIs, OF graph, platform resources, syscon/regmap, clocks, delays, and local KMB DSI/register definitions.

## Integration Points
`kmb_drv.c` invokes host/bridge init during probe, calls DSI init/MMIO/clock/encoder helpers, and unregisters the host on remove. `kmb_crtc.c` calls mode set during atomic enable. The downstream bridge is expected to be an I2C-configured bridge such as ADV7535.

## Risks
The file uses global singleton host/device/bridge pointers, so multiple instances would not be isolated. Host transfer/attach/detach are stubs because the expected bridge configures over I2C. DPHY/PLL programming uses many hardware magic values and polling timeouts. Low-rate lane switching and fixed RGB888 assumptions can reject or misprogram unusual modes.

## Test/Build Signals
Build validates MIPI/bridge API usage. Runtime signals include host registration, deferred probe resolution, bridge connector creation, MIPI clocks at 24 MHz, PLL lock, DPHY init completion, and visible DSI video.
