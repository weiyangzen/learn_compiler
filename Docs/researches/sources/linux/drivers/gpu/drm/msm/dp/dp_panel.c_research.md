# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_panel.c

## Purpose

`dp_panel.c` represents the DP/eDP sink-facing panel abstraction. It reads DPCD and EDID over AUX, determines link parameters within sink, LTTPR, and board limits, computes supported bpp, exposes modes, handles compliance EDID responses, programs timing registers, controls the test pattern generator, and emits VSC SDP packets for YUV420 output.

## Important APIs/Data Structures

- `struct msm_dp_panel_private` wraps public `struct msm_dp_panel` with device, DRM device, AUX, link, mapped link/P0 register bases, and a `panel_on` flag.
- Public APIs include `msm_dp_panel_read_sink_caps()`, `msm_dp_panel_get_modes()`, `msm_dp_panel_get_mode_bpp()`, `msm_dp_panel_init_panel_info()`, `msm_dp_panel_timing_cfg()`, `msm_dp_panel_handle_sink_request()`, `msm_dp_panel_tpg_config()`, VSC SDP enable/disable helpers, and allocation/free helpers.
- Register helpers write link and P0 interface registers with ordering-sensitive `writel()` for programming sequences.
- `DP_INTF_CONFIG_DATABUS_WIDEN` controls wide-bus interface mode.

## Control Flow

Sink capability reading starts with DPCD caps, VSC SDP support detection, DP revision extraction, and LTTPR lane/rate limits. For eDP 1.4 and newer, it reads `DP_SUPPORTED_LINK_RATES`, chooses the highest supported rate within DT and LTTPR limits, and enables LINK_RATE_SET when appropriate. Otherwise it falls back to `MAX_LINK_RATE`. Lane count is limited by DPCD, DT maximums, and LTTPR capability. Enhanced framing and PSR capability are cached.

`msm_dp_panel_read_sink_caps()` validates the chosen rate and lane count, handles branch-device sink count zero as disconnect, reads downstream info, replaces the cached EDID, and updates the connector. Mode enumeration simply adds modes from cached EDID. Bpp selection chooses compliance-test bit depth when video testing or otherwise steps down from EDID bpp to 30/24/18 bpp until mode pixel rate fits available link bandwidth.

Timing configuration writes total, sync start, sync width/polarity, active area, and wide-bus state to DP registers, then emits a VSC SDP for YUV420 modes if needed and marks the panel on. Test-pattern configuration writes interface timing and BIST/TPG registers only when the panel is already on. VSC SDP programming packs the header, writes payload dwords, toggles GEN0 SDP enable and MISC VSC bits, and triggers update behavior for older hardware revisions.

## Dependencies

The file depends on DRM connector, EDID, OF, DP helper, and VSC SDP packing APIs; Linux MMIO; byte order helpers; and local `dp_reg.h`, `dp_link.h`, and `dp_utils.h`.

## Integration Points

- `dp_display.c` calls sink-cap reads on HPD high, mode reads through bridge get-modes, timing setup during stream enable, and sink-request handling for EDID compliance tests.
- `dp_link.c` supplies link state, LTTPR caps, test bit depth, and response helpers.
- `dp_ctrl.c` relies on `msm_dp_panel.link_info` and `msm_dp_mode` when programming link training and stream parameters.
- `dp_utils.c` is used to pack SDP headers with parity before writing generic SDP registers.
- Connector EDID state and subconnector data are updated for DRM users.

## Risks

- Link-rate selection must satisfy sink, LTTPR, and board limits; mistakes can train an unsupported rate or underutilize the link.
- EDID failure handling distinguishes unplug timeouts from generic read failure, and stale EDID must be freed before replacement.
- YUV420 output depends on both sink VSC SDP support and correct VSC SDP packet content.
- Timing programming uses raw register writes; polarity, porch, or wide-bus mistakes directly affect output.
- `panel_on` gates TPG programming, so debugfs TPG requests before stream enable are deferred silently.

## Test/Build Signals

- Build coverage checks compatibility with DRM EDID and DP helper APIs.
- HPD tests should show successful DPCD read, EDID update, mode addition, and valid link rate/lane logs.
- eDP tests should cover supported-link-rate tables and PSR capability reads.
- Mode tests should validate bpp fallback against link bandwidth and compliance-test bit depths.
- Output tests should cover RGB, YUV420 with VSC SDP, wide-bus enabled and disabled, TPG enable/disable, and EDID checksum compliance requests.
