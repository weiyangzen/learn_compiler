# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_detection.c

## Purpose
Manages link and sink detection state. It detects connector presence, determines signal type, reads DP/DPCD/EDID/dongle capabilities, creates or removes local sinks, handles MST topology transitions, verifies DP link capability, and exposes HDCP/status/remote-sink helpers.

## Important APIs/Data Structures
- Exports `link_detect`, `link_detect_connection_type`, `link_add_remote_sink`, `link_remove_remote_sink`, `link_reset_cur_dp_mst_topology`, `link_get_status`, `link_is_hdcp14`, `link_is_hdcp22`, and `link_clear_dprx_states`.
- Uses `struct dc_link`, `struct dc_sink`, `struct display_sink_capability`, `struct dpcd_caps`, `struct dc_edid`, `struct audio_support`, `struct dc_link_settings`, and MST topology manager helpers.
- Defines constants for MST hub workarounds, DP-HDMI dongle signature, and link capability verification retry count.

## Control Flow
- Signal detection starts from connector/encoder type, adjusts HDMI/DVI based on audio support, checks DP sink presence, and handles passive DP dongle fallback.
- DP detection reads DPCD capabilities for AUX sinks or probes passive dongles over I2C, updates dongle/DPCD fields, handles external DP bridge quirks, and limits DPIA reported rate to HBR3.
- Connection type detection uses LVDS/eDP shortcuts, analog DDC header probing and DAC load detect, HPD for physical links, and DPIA HPD query for USB4 endpoints.
- Local sink detection disconnects stale sinks, builds a new sink on connection, reads EDID, handles analog-without-EDID cases, reads SCDC/MCCS/HDCP data, applies eDP panel defaults, initializes DP trace, and preserves the previous sink when EDID/MCCS are unchanged.
- `link_detect` verifies link capability after local sink detection, starts MST topology manager for MST-capable DP sinks, and stops MST topology when transitioning away from MST.

## Dependencies
- Includes DPMS/HWSS, DDC, HPD, DPCD, DP capability, DPIA, PHY, training, DPIA bandwidth, DP trace, encoder config, DM helpers, and clock manager headers.
- Depends on platform helpers for EDID parsing, I2C/AUX transfer, HDCP messages, MST manager start/stop, power sequencing, and link training verification.

## Integration Points
- Registered into `link_service` by `link_factory.c`.
- Feeds DPMS and validation by populating `local_sink`, `remote_sinks`, `dpcd_caps`, `reported_link_cap`, `verified_link_cap`, `type`, `aux_mode`, HDCP caps, and workarounds.
- MST detection delegates downstream device handling to the DRM/DM MST topology manager.

## Risks
- Detection has many hardware-specific fallbacks; regressions can present as missing monitors, wrong HDMI/DVI classification, or unnecessary destructive link training.
- eDP power sequencing and USB-C alt-mode waiting are timing sensitive.
- Reusing previous sinks on same EDID depends on MCCS comparison to catch FreeSync changes.
- DP tunnel bandwidth allocation mode is enabled during detection and must remain synchronized with DPMS allocation/deallocation.

## Test/Build Signals
- Build should cover all linked protocol helpers and MST/HDCP/EDID integrations.
- Runtime validation should include HPD and HPDRX events, passive and active DP dongles, analog DDC/load-detect, eDP boot/resume, USB4 DPIA, MST branch connect/disconnect, HDCP caps, and EDID failure modes.
