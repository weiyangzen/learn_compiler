# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_helpers.c

## Purpose

`amdgpu_dm_helpers.c` implements the Display Core helper callbacks for AMDGPU DM. It adapts DC's platform-independent helper interface to Linux DRM, I2C, DP AUX/DPCD, MST topology, EDID, DMUB, GPU memory, panel configuration, DSC programming, DP compliance testing, periodic detection, adaptive sync, and MCCS/VCP operations.

## Important APIs/Data Structures

Major helper groups:

- EDID:
  - `dm_helpers_read_local_edid()`
  - `dm_helpers_parse_edid_caps()`
  - `dm_helpers_read_acpi_edid()`
  - `dm_helpers_read_vbios_hardcoded_edid()`
  - `apply_edid_quirks()`
- DP AUX/I2C:
  - `dm_helpers_dp_read_dpcd()`
  - `dm_helpers_dp_write_dpcd()`
  - `dm_helpers_submit_i2c()`
  - `dm_helpers_is_dp_sink_present()`
- MST:
  - `dm_helpers_dp_mst_write_payload_allocation_table()`
  - `dm_helpers_dp_mst_poll_for_allocation_change_trigger()`
  - `dm_helpers_dp_mst_send_payload_allocation()`
  - `dm_helpers_dp_mst_update_mst_mgr_for_deallocation()`
  - `dm_helpers_dp_mst_start_top_mgr()`
  - `dm_helpers_dp_mst_stop_top_mgr()`
- DSC and DP features:
  - `dm_helpers_dp_write_dsc_enable()`
  - `dm_helpers_mst_enable_stream_features()`
  - Synaptics hub workaround helpers
- DMUB:
  - `dm_helper_dmub_aux_transfer_sync()`
  - `dm_helpers_dmub_set_config_sync()`
  - `dm_helpers_dmub_outbox_interrupt_control()`
- Panel and memory:
  - `dm_helpers_init_panel_settings()`
  - `dm_helpers_override_panel_settings()`
  - `dm_helpers_allocate_gpu_mem()`
  - `dm_helpers_free_gpu_mem()`
- Testing/adaptive sync/MCCS:
  - `dm_helpers_dp_handle_test_pattern_request()`
  - `dm_get_adaptive_sync_support_type()`
  - `dm_helpers_read_mccs_caps()`
  - `dm_helpers_mccs_vcp_set()`

Local MCCS data structures include `enum mccs_op_code`, `enum mccs_op_buff_size`, `enum vcp_reply_mask`, and `union vcp_reply`.

## Control Flow

EDID read flow chooses an adapter based on AUX mode, DDC hardware availability, and embedded-panel status. It prepares DDC if supported, retries up to 25 times, prefers ACPI EDID for internal panels, falls back to VBIOS hardcoded EDID when no DDC exists, otherwise reads via DDC, updates DRM connector EDID state, copies raw EDID into `dc_sink`, and parses DC EDID caps. DP compliance EDID checksum responses are written through DPCD when requested.

MST payload flow uses DRM MST atomic payload state as the source of truth. For enable, it calls `drm_dp_add_payload_part1()` and mirrors the new payload into a DC allocation table. For disable, it reconstructs the old payload slots, calls `drm_dp_remove_payload_part1()` or part2 deallocation helpers, and updates AMD MST progress status flags.

DSC enable flow distinguishes MST from SST/eDP. MST writes either virtual DPCD, passthrough AUX, or a Synaptics non-virtual DPCD path with FIFO reset workaround. SST/eDP writes `DP_DSC_ENABLE` directly when the sink or DP-HDMI converter path supports it.

DP test pattern flow finds the active root pipe for the link, maps DPCD test pattern/color-depth/pixel-format requests into DC test pattern enums and stream timing fields, updates DSC config if timing changes, adjusts clock state for compliance, and calls `dc_link_dp_set_test_pattern()`.

MCCS flow builds DDC/CI VCP request or set packets with checksums, sends them over the link's I2C/DDC adapter, retries on missing/null responses, and uses VCP values to discover or enable FreeSync support on eligible HDMI/DP converter paths.

## Dependencies

The file depends on DRM EDID helpers, DRM MST helpers, I2C, ACPI video, DP AUX/DPCD helpers, AMD DC types, AMDGPU DM connector/MST types, DMUB transfer functions, clock manager functions, and panel/link service hooks.

Important external functions include `drm_edid_read_ddc()`, `drm_dp_dpcd_read/write()`, `drm_dp_mst_topology_mgr_set_mst()`, `drm_dp_add_payload_part*()`, `drm_dp_remove_payload_part*()`, `drm_dp_check_act_status()`, `dc_link_*`, `amdgpu_dm_process_dmub_*`, `dm_allocate_gpu_mem()`, and `dm_free_gpu_mem()`.

## Integration Points

- DC calls these helpers through its OS/helper abstraction during link detection, EDID parsing, MST payload allocation, AUX/I2C transactions, test-pattern handling, and panel setup.
- DRM connector state is updated by EDID reads and MST topology operations.
- DMUB AUX/set-config requests route through AMDGPU DM synchronous command functions.
- HDCP transport code uses the I2C and DPCD helpers indirectly.
- Debugfs code uses `dm_helpers_dp_read_dpcd()` for eDP ILR reporting and programming.

## Risks

- EDID retry/error handling must avoid leaking `drm_edid` allocations; early returns after `drm_edid_raw()` checks are sensitive.
- MST payload mirroring assumes DRM MST state is stable during commit tail and that DC allocation order follows DRM payload order.
- Some functions are explicit TODO stubs (`dm_set_dcn_clocks`, timeout handlers, hblank reduction, MST bandwidth update, fullscreen/HDR checks, PHY clock), so callers must tolerate no-op behavior.
- Synaptics workaround uses hardcoded remote-control addresses and timing; wrong hub identification or AUX failure can break DSC bring-up.
- MCCS DDC/CI operations are timing-sensitive and rely on retry sleeps and sink behavior.
- DP test pattern handling mutates live stream timing and clock state for compliance testing.

## Test/Build Signals

- Build signals cover broad integration with DRM EDID/MST APIs, DC helper prototypes, I2C, ACPI, and DMUB command paths.
- Runtime validation should include EDID reads through AUX, native DDC, ACPI, and VBIOS embedded-panel fallback where available.
- MST tests should cover payload allocation/deallocation, ACT polling, topology start/stop, and progress flags.
- DSC tests should cover SST, eDP, MST virtual DPCD, passthrough AUX, and Synaptics dock paths.
- DP compliance tests should exercise test-pattern handling and EDID checksum response.
- MCCS/FreeSync tests should use HDMI and eligible DP-HDMI PCON devices.
