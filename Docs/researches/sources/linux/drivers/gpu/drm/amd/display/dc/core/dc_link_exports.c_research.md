# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_link_exports.c

## Purpose

`dc_link_exports.c` is the public Display Core link API translation layer. Its file policy states that exported DC link functions should be declared in public headers and implemented here as thin calls into internal link functionality. The file exposes link discovery, detection, I2C/AUX access, DisplayPort training/test helpers, bandwidth/capability queries, HDCP checks, eDP panel controls, PSR/Replay/PR controls, HPD handling, and tunneling/ALPM wrappers without adding substantial new behavior.

## Important APIs and Data Structures

- Link enumeration and eDP helpers: `dc_get_link_at_index()`, `dc_get_edp_links()`, and `dc_get_edp_link_panel_inst()`.
- Detection/status/security: `dc_link_detect()`, `dc_link_detect_connection_type()`, `dc_link_get_status()`, `dc_link_is_hdcp14()`, `dc_link_is_hdcp22()`, `dc_link_clear_dprx_states()`, and `dc_link_reset_cur_dp_mst_topology()`.
- Bandwidth/resource helpers: `dc_link_bandwidth_kbps()`, `dc_link_required_hblank_size_bytes()`, `dc_get_cur_link_res_map()`, `dc_restore_link_res_map()`, `dc_link_update_dsc_config()`, `dc_link_bw_kbps_from_raw_frl_link_rate_data()`, and `dc_link_validate_dp_tunneling_bandwidth()`.
- I2C/AUX helpers: `dc_get_oem_i2c_device()`, `dc_is_oem_i2c_device_present()`, `dc_submit_i2c()`, `dc_submit_i2c_oem()`, and `dc_link_aux_transfer_raw()`.
- DP training/test/capability helpers: `dc_link_dp_handle_automated_test()`, `dc_link_dp_set_test_pattern()`, `dc_link_set_drive_settings()`, `dc_link_set_preferred_link_settings()`, `dc_link_set_preferred_training_settings()`, DP trace accessors, max encoder capability, MST encoding decision, highest encoding format, sink presence, FEC support/decision, LTTPR mode, HPD IRQ parsing/handling, receiver power control, and USB4 bandwidth allocation.
- eDP and panel power features: backlight get/set in PWM and nits, PSR, Replay, Panel Replay, T12 wait, HPD state/control/filter, and ALPM support.

The dominant objects are `struct dc`, `struct dc_link`, `struct dc_link_settings`, `struct ddc_service`, `struct i2c_command`, `struct aux_payload`, `struct pipe_ctx`, and several DP/eDP-specific state/config structures. Most functions dispatch through `dc->link_srv` or `link->dc->link_srv`.

## Control Flow

Most functions are single-step wrappers: validate or derive a small argument, then call the matching `link_srv` operation. Examples include detection, HDCP capability, bandwidth calculation, DP trace reads, link-loss handling, FEC checks, eDP backlight control, PSR/Replay/PR operations, HPD control, and ALPM queries.

A few functions contain small local logic. `dc_get_link_at_index()` rejects indexes greater than or equal to `MAX_LINKS`. `dc_get_edp_links()` scans `dc->links[]` up to `link_count`, skips null entries, and collects eDP links until `MAX_NUM_EDP`. `dc_get_edp_link_panel_inst()` returns the ordinal eDP panel instance by comparing the target link against the collected eDP list. OEM I2C helpers check whether `dc->res_pool->oem_device` exists before calling DCE I2C helpers. `dc_link_set_drive_settings()` first obtains the current link resource and then applies DP drive settings. `dc_link_get_highest_encoding_format()` maps DP dongle and verified-link encoding information to the public `enum dc_link_encoding_format`.

## Dependencies

The file includes `link_service.h` and `dce/dce_i2c.h`. It depends on the `link_srv` function table attached to `struct dc`, DCE I2C helpers, public DC link structures, DP/eDP constants, and link capability fields such as `connector_signal`, `dpcd_caps`, and `verified_link_cap`.

Nearly all behavior depends on internal link service implementations reached through `dc->link_srv`. This file does not own low-level link training, AUX transaction, HPD, eDP, or DSC algorithms; it forwards public calls to those subsystems.

## Integration Points

This file is the bridge between public Display Core link APIs and internal link services. Callers outside the link subsystem can use stable `dc_*` exports while link internals remain behind `link_srv`. Public header additions for link functionality are expected to add their implementation here.

The file also integrates public I2C submission with DCE I2C services and exposes DisplayPort/eDP feature control to higher driver layers. `dc_link_update_dsc_config()` connects pipe/stream state to link service DSC configuration, while resource-map helpers expose current link resource allocation state.

## Risks

- Many wrappers do not null-check `dc`, `link`, `link->dc`, `dc->link_srv`, or callback slots. They rely on public API callers passing initialized DC/link objects.
- `dc_submit_i2c()` indexes `dc->links[link_index]` without a local bounds or null check, unlike `dc_get_link_at_index()`.
- Because this file is intended to be behavior-free glue, adding policy or side effects here would split link semantics between exports and `link_srv`.
- `dc_get_edp_link_panel_inst()` returns true for an eDP link even if the link was not found in the collected list; in normal use the link should belong to the same `dc`, but cross-DC or stale pointers could produce a misleading ordinal.
- `dc_link_get_highest_encoding_format()` has an empty HDMI branch and returns unspecified for unsupported/unhandled cases. Callers must handle `DC_LINK_ENCODING_UNSPECIFIED`.

## Test and Build Signals

Build coverage should catch public-header signature mismatches, missing `link_srv` callbacks, and structure field drift. Runtime coverage should exercise link detection, HPD/HPD IRQ handling, DP training/test patterns, AUX/I2C transactions, eDP backlight and PSR/Replay/PR controls, FEC decisions, DSC update, MST encoding decisions, USB4 bandwidth allocation, and ALPM queries.

Expected signals are successful AMDGPU Display Core build, no null-pointer faults through exported link APIs, correct link/service logs during hotplug and training, working panel backlight/PSR controls on eDP, and correct behavior for public callers that use these exports. There are no local unit tests in this file; validation is primarily integration and hardware oriented.
