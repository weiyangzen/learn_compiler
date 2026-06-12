# Research: sources/linux/include/drm/display/drm_dp_helper.h

## Purpose
This header declares higher-level DisplayPort helper APIs built on `drm_dp.h`. It covers link-training status parsing, AUX/DPCD access, downstream-port capability interpretation, LTTPR handling, AUX bus registration, eDP backlight control, optional CEC-over-AUX, compliance test patterns, PCON HDMI conversion, DSC/throughput helpers, bandwidth overhead, and SDP packing.

## Important APIs/data structures
- Link helpers include channel-equalization, clock-recovery, adjust-request, 128b/132b, training delay, and link-rate conversion APIs.
- `struct drm_dp_vsc_sdp` and `struct drm_dp_as_sdp` model VSC and Adaptive-Sync SDP content for logging/support checks and packing.
- `struct drm_dp_aux_msg` describes one AUX transaction; `struct drm_dp_aux` is the core AUX channel object with I2C adapter, device/DRM pointers, CRTC pointer, hardware mutex, CRC work, transfer/wait callbacks, counters, CEC state, and flags for remote/powered/probe quirks.
- Inline DPCD helpers wrap `drm_dp_dpcd_read()`/`write()` and enforce full-transfer semantics, with byte-by-byte fallback in `drm_dp_dpcd_read_data()`.
- Capability helpers parse DPCD, downstream ports, sink count, LTTPR caps, descriptors, quirks, and subconnector properties.
- `struct drm_dp_desc` and `enum drm_dp_quirk` capture sink/branch identity and known workaround flags.
- `struct drm_edp_backlight_info` plus backlight APIs manage AUX-controlled eDP brightness.
- Optional CEC functions compile to no-ops when CEC-over-AUX is disabled.
- PCON and DSC helpers expose FRL preparation/configuration, HDMI link status, DSC PPS override, color conversion, and bandwidth calculations.

## Control flow
Drivers initialize a `drm_dp_aux`, provide its `transfer()` callback, then register it to expose I2C-over-AUX. Link bring-up reads DPCD caps, computes link limits, trains the link using status/adjust helpers, optionally handles LTTPRs, powers links up/down, and configures payload/PCON/DSC features. Downstream helper calls turn raw DPCD/port data into connector properties and mode limits. eDP drivers can initialize AUX backlight and use enable/set/disable operations. Optional CEC helpers react to IRQ/EDID/connector lifecycle events.

## Dependencies
The header includes Linux delay and I2C headers plus `drm/display/drm_dp.h` and `drm/drm_connector.h`. It references DRM devices, connectors, CRTCs, EDID wrappers, panels, printers, seq files, CEC adapters, mutexes, work items, and Kconfig options.

## Integration points
This is the primary integration point for DisplayPort drivers, eDP panel drivers, MST helpers, AUX bus users, CEC-over-AUX, PCON HDMI conversion, DSC helpers, and DRM connector property setup. The `transfer()` callback boundary separates generic DP protocol code from hardware-specific AUX controllers.

## Risks
AUX callbacks may run while hardware or panels are powered down, so implementations must fail cleanly. Inline wrappers differ in return conventions from raw reads/writes. The multi-byte read fallback hides known hub firmware bugs but can change timing. Quirk flags require driver-specific handling. Kconfig stubs can make optional CEC/backlight features silently disappear.

## Test/build signals
Build signals include broad DP driver compilation under combinations of KMS helper, backlight, and CEC Kconfig settings. Runtime signals include successful AUX registration, EDID/DDC reads, DPCD capability reads, robust link training, proper LTTPR handling, downstream property updates, eDP backlight control, CEC events when enabled, PCON FRL/DSC negotiation, and valid VSC SDP packing.
