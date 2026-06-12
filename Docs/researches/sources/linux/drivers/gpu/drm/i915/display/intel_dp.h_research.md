# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp.h

## Purpose

`intel_dp.h` is the public interface for i915 DisplayPort/eDP functionality implemented mainly by `intel_dp.c`. It exposes link math, capability queries, connector lifecycle hooks, atomic compute helpers, DSC/FEC helpers, SDP/infoframe helpers, hotplug/link recovery entry points, eDP backlight hooks, MST suspend/resume hooks, and joiner candidate iteration.

## Important APIs and Data Structures

- `struct link_config_limits` carries the DP link solver's bounds: min/max link rate, min/max lane count, pipe bpp range, and fixed-point link bpp range.
- Connector/lifecycle APIs include `intel_dp_init_connector()`, `intel_dp_connector_sync_state()`, `intel_dp_encoder_suspend()`, `intel_dp_encoder_shutdown()`, `intel_dp_encoder_flush_work()`, `intel_dp_sync_state()`, and `intel_dp_initial_fastset_check()`.
- Modeset and link APIs include `intel_dp_compute_config()`, `intel_dp_compute_config_late()`, `intel_dp_compute_config_limits()`, `intel_dp_set_link_params()`, `intel_dp_reset_link_params()`, `intel_dp_link_check()`, `intel_dp_check_link_state()`, `intel_dp_get_active_pipes()`, and `intel_dp_flush_connector_commits()`.
- Capability and bandwidth APIs include `intel_dp_is_edp()`, `intel_dp_is_uhbr()`, `intel_dp_max_link_rate()`, `intel_dp_max_lane_count()`, `intel_dp_max_common_rate()`, `intel_dp_max_common_lane_count()`, `intel_dp_common_rate()`, `intel_dp_rate_index()`, `intel_dp_link_config_index()`, `intel_dp_link_config_get()`, `intel_dp_link_required()`, `intel_dp_effective_data_rate()`, `intel_dp_max_link_data_rate()`, `intel_dp_config_required_rate()`, and `intel_dp_link_params_valid()`.
- DSC/FEC APIs include `intel_dp_has_dsc()`, `intel_dp_supports_fec()`, `intel_dp_supports_dsc()`, `intel_dp_needs_8b10b_fec()`, `intel_dp_dsc_reset_config()`, `intel_dp_dsc_compute_config()`, `intel_dp_dsc_compute_max_bpp()`, `intel_dp_dsc_valid_compressed_bpp()`, `intel_dp_dsc_get_slice_count()`, `intel_dp_dsc_bpp_step_x16()`, `intel_dp_compute_min_compressed_bpp_x16()`, and sink decompression enable/disable helpers.
- SDP/color/panel APIs include `intel_dp_limited_color_range()`, `intel_dp_min_bpp()`, `intel_dp_output_format_link_bpp_x16()`, `intel_dp_needs_vsc_sdp()`, `intel_dp_set_infoframes()`, `intel_read_dp_sdp()`, `intel_dp_sdp_min_guardband()`, `intel_dp_in_hdr_mode()`, and `intel_dp_has_gamut_metadata_dip()`.
- `intel_dp_unused_lane_mask()` is an inline helper that builds a four-lane mask of unused lanes for a requested lane count.
- `for_each_joiner_candidate()` iterates possible joined-pipe counts filtered by `intel_dp_joiner_candidate_valid()`.

## Control Flow

This header does not implement major control flow, but it defines the call graph boundaries used by the rest of the display driver. Initialization code calls `intel_dp_init_connector()`, then modeset paths call `intel_dp_compute_config()` and `intel_dp_compute_config_late()`. Hotplug and link-check workers call `intel_dp_hpd_pulse()`, `intel_dp_check_link_state()`, and `intel_dp_link_check()`. Atomic enable/disable code uses the DSC decompression, protocol-converter, infoframe, and power helpers declared here. Suspend/resume and teardown code use the encoder and MST lifecycle functions.

The `for_each_joiner_candidate()` macro establishes the mode-validation/configuration iteration pattern for 1 through `I915_MAX_PIPES` joined-pipe candidates, while `struct link_config_limits` is passed through the DP link solver and DSC solver to keep link and pipe constraints together.

## Dependencies

The header includes only `<linux/types.h>` and forward-declares DRM/i915 types to avoid pulling in the full display type graph. It depends on enum definitions for output format, pipe, and port from included users, plus the concrete definitions of `struct intel_dp`, `struct intel_connector`, `struct intel_crtc_state`, `struct intel_encoder`, `struct intel_digital_port`, `struct intel_atomic_state`, and DRM connector/encoder state types at implementation sites.

## Integration Points

- `intel_dp.c` is the primary implementation for these declarations.
- DDI/encoder code uses the compute, sync, link, infoframe, and protocol-converter hooks.
- MST code uses common link, DSC, active-pipe, and suspend/resume helpers.
- Atomic connector/CRTC code uses `link_config_limits`, DSC/FEC helpers, color-range helpers, and late SDP guardband helpers.
- eDP panel and backlight paths use the eDP backlight and VBT bpp helpers.
- Hotplug code calls `intel_dp_hpd_pulse()` and link recovery functions from interrupt/workqueue contexts.

## Risks

The header is a wide ABI inside the i915 display subsystem. Signature changes can ripple across DDI, MST, atomic modeset, HDCP, PSR/ALPM, audio, and panel code. The duplicated `intel_edp_fixup_vbt_bpp()` and `intel_dp_supports_fec()` declarations should be treated carefully to avoid further declaration drift.

Several APIs assume that callers already hold the right locks or have valid DPCD/link state. The header does not encode those preconditions, so misuse can compile cleanly but fail during hotplug, resume, or link retraining.

Fixed-point bpp values use q4 units in some APIs and integer bpp in others. Mixing `pipe_bpp`, link bpp x16, compressed bpp x16, and bpc values is a common integration hazard.

## Test and Build Signals

Build signals are direct: any declaration mismatch with `intel_dp.c` or call sites will fail compilation. Runtime validation is indirect through DP connector initialization, mode validation, MST, DSC, HPD, infoframe programming, eDP panel setup, and link recovery tests. Header-only risk is best covered by building broad i915 display configurations and exercising both SST and MST atomic paths that use the declared helpers.
