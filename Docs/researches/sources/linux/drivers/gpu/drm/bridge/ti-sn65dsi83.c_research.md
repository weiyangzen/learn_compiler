# Research: sources/linux/drivers/gpu/drm/bridge/ti-sn65dsi83.c

## Purpose

`ti-sn65dsi83.c` is an I2C DRM bridge driver for TI SN65DSI83 and SN65DSI84 MIPI DSI-to-LVDS bridges. It configures DSI receiver, LVDS PLL, LVDS output format, timing registers, optional dual-link LVDS behavior for SN65DSI84, error interrupt or polling-based recovery, and attachment to a downstream LVDS panel bridge.

## Important APIs and Data Structures

- `enum sn65dsi83_channel`, `enum sn65dsi83_lvds_term`, and `enum sn65dsi83_model` describe LVDS channel, termination, and supported chip variants.
- `struct sn65dsi83` stores bridge, device/regmap, generated MIPI DSI device, panel bridge, enable GPIO, vcc regulator, dual-link flags, LVDS electrical configuration, IRQ, delayed monitor work, and reset work.
- `sn65dsi83_regmap_config` defines readable, writeable, and volatile 8-bit register ranges with Maple cache.
- `lvds_vod_swing_data_table` and `lvds_vod_swing_clock_table` map requested output swing ranges and termination to hardware configuration indices.
- `sn65dsi83_funcs` supplies attach/detach, atomic pre-enable/enable/disable, mode validation, and input bus format negotiation.

## Control Flow

Probe allocates state, initializes reset and monitor work, identifies model from OF or I2C ID, obtains optional enable GPIO in reset state, waits for reset-low timing, parses LVDS endpoints and regulator, initializes regmap, requests an IRQ if provided, adds the bridge, and attaches to the upstream MIPI DSI host. The DSI device uses RGB888 burst video with no HFP/HBP/HSA packets and no EOT packet.

Atomic pre-enable enters the bridge critical section, enables `vcc`, deasserts reset, reads the selected output LVDS bus format from bridge state, retrieves the adjusted CRTC mode, clears reset and disables PLL, programs LVDS and DSI clock ranges/divider, sets lane configuration, output polarity, bpp and JEIDA/SPWG format, LVDS electrical parameters, active area and porch/sync timing registers, enables the PLL, polls for lock, triggers soft reset, waits 10 ms, and registers a devm cleanup action. Atomic enable clears initialization error status, checks for unexpected status bits, and starts either IRQ-driven or delayed-work polling error monitoring. Atomic disable releases the cleanup action, which disables IRQ/polling, pulls enable low, disables vcc, and marks regcache dirty.

## Dependencies

The driver depends on DRM bridge atomic helpers, DRM OF/LVDS helpers, DRM MIPI DSI helpers, regmap, I2C, GPIO, regulators, IRQ/workqueues, OF graph, and media bus format definitions. It requires a downstream bridge on LVDS port 2 and an upstream DSI host on port 0. Optional channel B endpoint parsing is used for electrical settings and dual-link detection on models other than SN65DSI83.

## Integration Points

The driver is a DSI peripheral upstream and an LVDS bridge downstream. It attaches the downstream panel bridge directly, advertises connector type LVDS, and sets `pre_enable_prev_first` so upstream state is enabled in the correct order. For SN65DSI84, `drm_of_lvds_get_dual_link_pixel_order()` determines dual-link mode and even/odd swap. Error handling integrates with DRM bridge enter/exit helpers and can reset the associated CRTC path if the bridge reports link errors or stops responding.

## Risks

Bridge recovery is intentionally aggressive: IRQ or polling errors can schedule a full pipe reset. PLL unlock is ignored because some hardware reports it spuriously, which reduces false resets but may hide real PLL problems. `sn65dsi83_parse_lvds_endpoint()` assumes endpoint nodes exist for the queried channels and reads optional electrical properties, so malformed graph data can cause parsing failures. Cleanup is registered during pre-enable and released on disable; failed partial pre-enable paths must keep this balanced. Mode validation only checks the 25-154 MHz LVDS clock range, while DSI clock/lane constraints are handled indirectly by register calculations.

## Test and Build Signals

Build should cover I2C, regmap, DRM bridge, DRM MIPI DSI, DRM OF/LVDS helpers, GPIO, regulators, IRQ, and workqueue support. Runtime signals include successful DSI host attach, PLL lock within timeout, no unexpected IRQ status after enable, stable IRQ or polling monitor behavior, correct JEIDA/SPWG and 18/24 bpp output selection, correct dual-link pixel order on SN65DSI84, and successful reset recovery when injected DSI/LVDS errors are reported.
