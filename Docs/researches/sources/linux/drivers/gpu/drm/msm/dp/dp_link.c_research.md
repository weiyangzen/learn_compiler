# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_link.c

## Purpose

`dp_link.c` manages DisplayPort link capability limits, DPCD request parsing, compliance-test state, sink status changes, PHY voltage/pre-emphasis requests, sink power management, and Device Tree lane/link-rate constraints for MSM DP. It is the link-layer state holder between AUX transactions, panel capability reading, and controller link training.

## Important APIs/Data Structures

- `struct msm_dp_link_private` contains the public `struct msm_dp_link`, AUX pointer, cached link status bytes, previous sink count, pending test request, DRM device pointer, and a mutex for sink power state changes.
- `struct msm_dp_link_request` stores raw automated-test request fields: requested test type, link rate, and lane count.
- Public APIs include `msm_dp_link_process_request()`, `msm_dp_link_adjust_levels()`, `msm_dp_link_psm_config()`, `msm_dp_link_send_test_response()`, `msm_dp_link_send_edid_checksum()`, `msm_dp_link_get_colorimetry_config()`, `msm_dp_link_get_test_bits_depth()`, `msm_dp_link_reset_phy_params_vx_px()`, and `msm_dp_link_get()`.
- DT parsing fills `max_dp_lanes`, `lane_map[]`, and `max_dp_link_rate`.

## Control Flow

`msm_dp_link_get()` allocates private state, stores the AUX channel, initializes the power-state mutex, and parses Device Tree. Lane count is read from output endpoint `data-lanes` with legacy fallback; lane mapping uses endpoint or node `data-lanes`, fills missing physical lanes in ascending order, and defaults to one-to-one. `link-frequencies` supplies a maximum link rate, falling back to HBR2.

When IRQ_HPD or HPD-high processing calls `msm_dp_link_process_request()`, the module clears previous request data, reads sink count and DPCD link status, then parses automated-test request registers. It recognizes EDID read, downstream-port status change, link training, PHY test patterns, video/audio patterns, PSR errors, PSR capability changes, and normal link-status updates. Parsed outcomes are encoded in `msm_dp_link.sink_request` for the display and controller layers.

Compliance parsing validates audio sample rates, channel counts, audio periods, video bit depth, pattern type, timing parameters, test link rate, lane count, and PHY pattern selection. Successful parsing writes `DP_TEST_ACK` or `DP_TEST_EDID_CHECKSUM_WRITE`; validation failures set `DP_TEST_NAK`.

Link training helpers read adjustment requests from link status and clamp voltage swing and pre-emphasis to DP training limits, including the maximum pre-emphasis allowed for the chosen voltage level. Power management helpers write DPCD `DP_SET_POWER` D0/D3 under `psm_mutex`.

## Dependencies

This file depends heavily on DRM DP helper functions for DPCD access, sink count, link status, LTTPR fields, lane adjustment extraction, bandwidth code conversion, and DP constants. It also depends on DRM OF helpers and Linux OF graph APIs for lane and frequency constraints, plus `dp_panel.h` inline validation helpers.

## Integration Points

- `dp_display.c` calls request processing during HPD-high and IRQ_HPD handling, then routes `sink_request` bits to panel or controller handling.
- `dp_panel.c` consumes link limits and uses the public link info for sink capability clamping.
- `dp_ctrl.c` uses link parameters, lane map, and PHY voltage/pre-emphasis data during training and test-pattern programming.
- Compliance-test EDID responses require `dp_panel.c` to compute the checksum and call link response helpers.
- Sink D0/D3 transitions are called around DPCD reads and low-power behavior.

## Risks

- Automated-test parsing is strict; unsupported or malformed DPCD values can NAK compliance requests and alter later link state.
- Lane-map parsing fills unused lanes, so partial DT mappings must still be interpreted as a complete hardware map.
- `max_dp_link_rate` defaults to HBR2 when DT omits `link-frequencies`, which may be too high for board routing if DT is incomplete.
- Request state is reset at every process call, so users must consume `sink_request` promptly.
- Power-state writes ignore some retry details and can fail if the sink is asleep or disconnected during AUX operations.

## Test/Build Signals

- Build checks include use of current DRM DP helper prototypes and OF graph APIs.
- DT tests should cover endpoint and legacy `data-lanes`, partial lane maps, invalid lane values, omitted `link-frequencies`, and endpoint frequency limits.
- Runtime tests should cover link training IRQ_HPD, branch-device sink-count changes, EDID checksum test, video/audio test patterns, PHY test pattern requests, PSR error IRQs, and sink D0/D3 transitions.
- Link-training logs should show adjusted voltage/pre-emphasis values within `DP_TRAIN_LEVEL_MAX` and valid lane count/rate choices.
