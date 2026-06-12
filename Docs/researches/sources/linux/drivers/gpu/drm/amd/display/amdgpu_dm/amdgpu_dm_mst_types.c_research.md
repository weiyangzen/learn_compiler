# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_mst_types.c

## Purpose
This file adapts AMD Display Manager to DRM DisplayPort MST. It owns MST AUX transactions, dynamic MST connector creation and destruction, hotplug sideband handling, remote-sink lifecycle, PBN bandwidth calculations, and MST DSC validation/allocation. It is the bridge between DRM's MST topology manager and DC link/stream/sink objects.

## Important APIs/Data Structures
Key exported APIs are `amdgpu_dm_initialize_dp_connector`, `dm_dp_create_fake_mst_encoders`, `dm_handle_mst_sideband_msg_ready_event`, `dm_mst_get_pbn_divider`, `compute_mst_dsc_configs_for_state`, `pre_validate_dsc`, `needs_dsc_aux_workaround`, and `dm_dp_mst_is_port_support_mode`. Important local structures include `dsc_mst_fairness_params`, DRM `drm_dp_mst_topology_mgr`, `drm_dp_mst_port`, `drm_dp_mst_topology_state`, and AMD `amdgpu_dm_connector`, `dc_link`, `dc_stream_state`, `dc_sink`, and `dc_state`.

## Control Flow
DP connector initialization registers an AUX adapter and, for non-eDP links, initializes the MST topology manager with `dm_mst_cbs`. When DRM discovers an MST port, `dm_dp_add_mst_connector` creates a dynamic connector, attaches fake MST encoders, copies common properties, and links it to the root connector. Mode probing reads MST EDID, creates or refreshes a DC remote sink, restores HDCP state, updates FreeSync, validates DSC caps, and reads downstream-port metadata. Detect/unregister paths release remote sinks and clear connector MST state.

Sideband IRQ handling loops over ESI status, filters requested ready bits, dispatches `drm_dp_mst_hpd_irq_handle_event`, writes ACKs, and sends queued MST requests. DSC flow first tries uncompressed PBN allocation, then max compression, then fair BPP increase, then greedy DSC disable where bandwidth permits. `pre_validate_dsc` can clone a local DC state to precompute DSC and avoid unnecessary DRM mode changes.

## Dependencies
The file depends on DRM DP helper/MST/helper atomic APIs, DC link and DSC helpers, DC resource callbacks, AMD DM connector and HDCP state, debugfs connector hooks, and `CONFIG_DRM_AMD_DC_FP` for most DSC computations. It also uses DP DPCD constants and AMD-specific Synaptics branch workarounds.

## Integration Points
It plugs into DRM through `drm_connector_funcs`, `drm_connector_helper_funcs`, `drm_encoder_funcs`, and `drm_dp_mst_topology_cbs`. It plugs into DC through remote sink management, link capability queries, DSC config generation, and stream resource allocation. Atomic check paths rely on DRM MST time-slot reservation APIs.

## Risks
MST state spans DRM topology objects, AMD connector state, and DC sink references, so disconnect and unregister ordering is fragile. DSC allocation mutates stream timing and MST topology state during atomic validation; failures must restore PBN decisions correctly. AUX quirks for HPD disconnect and Synaptics hubs are hardware-specific and can mask real transport errors if applied too broadly. `pre_validate_dsc` allocates cloned streams and must release only clones.

## Test/Build Signals
Compile coverage requires both normal and `CONFIG_DRM_AMD_DC_FP` builds because large DSC blocks are guarded. Runtime signals include DP MST hotplug, EDID probing, ESI ACK behavior, DRM MST atomic time-slot checks, DSC-on/off multi-stream modes, Synaptics MST hub cases, and `DRM_DEBUG_DRIVER`/`drm_dbg_dp` logs from MST_DSC and AUX paths.
