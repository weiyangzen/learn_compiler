# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/link_dpms.c

## Purpose
Owns DPMS-related link programming sequences: blanking, link enable/disable, DSC setup, MST/SST payload allocation, USB4 bandwidth allocation, HDMI retimer/redriver programming, stream feature enabling, and audio/AVMute transitions.

## Important APIs/Data Structures
- Exports `link_set_dpms_on`, `link_set_dpms_off`, `link_resume`, blanking helpers, master-pipe lookup, MST payload increase/reduce, DSC helpers, PPS packet setup, and SST average time-slot calculation.
- Uses `struct pipe_ctx`, `struct dc_stream_state`, `struct dc_link`, `struct link_resource`, `struct link_hwss`, `struct display_stream_compressor`, `struct dccg`, `struct vpg`, `struct ext_hdmi_settings`, and MST allocation tables.
- Defines constants for MTP slot count, link training attempts, and bandwidth margin.

## Control Flow
- Blank helpers scan links and power down active DP/eDP streams using DPCD power state and stream encoder blanking.
- DPMS off mutes HDMI, disables audio, updates PSP stream config, blanks stream, deallocates USB4/MST/DP2 SST payloads, writes HDMI legacy/retimer settings, disables link and stream in signal-specific order, disables ASSR/DSC, resets HPO mux, powers down VPG, and handles eDP PSP workaround state.
- DPMS on sets up link encoder and OTG mux, programs stream attributes and infoframes, handles seamless/eDP fast boot shortcuts, sets up DSC before link training, optionally configures replay, enables the signal-specific link, enables stream, enables DSC on RX and PPS packets, allocates USB4/MST/SST payloads, unblanks, enables stream features, updates PSP, enables audio, and clears HDMI AVMute.
- Link enable dispatches to DP/eDP/MST/HDMI/LVDS/RGB/virtual helpers; DP performs power sequencing, OUI/cable ID writes, link training with retries/fallback, FEC enable, and backlight control.
- MST and DP2 SST payload paths update DPCD allocation tables, hardware allocation tables through HWSS, ACT polling, throttled VCP size, and HPO hblank width.

## Dependencies
- Includes link HWSS, validation, DP trace, DPCD/DDC/HPD, DP PHY/capability/training, eDP panel control, panel replay, DPIA bandwidth, DM helpers, encoder config, resource, DSC, DCCG, clock manager, atom firmware, and VPG.
- Depends on hardware sequencing callbacks in `dc->hwss`, link encoder callbacks, DRM/DM MST helpers, AUX/I2C helpers, fixed-point math, and PSP stream config callbacks.

## Integration Points
- Registered into `link_service` by `link_factory.c`.
- Consumes detection-populated link/sink/capability state and validation-selected link settings.
- Drives HWSS vtables from DIO, DPIA, HPO DP, HPO FRL, retimer, and virtual backends.

## Risks
- This file intentionally crosses stream/link boundaries; DSC comments note lock-order and sequencing ambiguity.
- DPMS ordering is signal-specific and fragile: DP1.x disables link before stream, while DP2/MST use a different order.
- MST/DP2 payload update failures can produce black screens but often continue after logging.
- HDMI retimer/redriver programming depends on BIOS integrated-info register tables and hard-coded defaults.
- USB4 bandwidth accounting for MST remote sinks must stay synchronized with sink array indices.

## Test/Build Signals
- Build must cover broad display configurations: DP, eDP, MST, HDMI, LVDS, analog, virtual, DSC, HPO, DPIA, panel replay, and PSP.
- Runtime validation should include DPMS on/off cycles, hotplug while DPMS changes, link training fallback, MST payload resize, DP2 SST payload allocation, USB4 bandwidth allocation, DSC enable/disable/update, HDMI retimer paths, audio, AVMute, and eDP backlight/power sequencing.
