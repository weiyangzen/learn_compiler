# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_mst_types.h

## Purpose
This header declares the AMD DM DisplayPort MST interface used by connector setup, sideband message handling, PBN calculation, DSC validation, and MST encoder creation.

## Important APIs/Data Structures
It defines Synaptics/Panamera branch constants, vendor-specific DPCD offsets, FEC overhead multipliers, and `enum mst_msg_ready_type`. The central data structure is `struct dsc_mst_fairness_vars`, which carries per-stream PBN, DSC enable state, target BPP in sixteenths, and the owning AMD DM connector during MST DSC allocation.

## Control Flow
Callers initialize a DP connector with `amdgpu_dm_initialize_dp_connector`, create fake encoders with `dm_dp_create_fake_mst_encoders`, dispatch MST sideband events with `dm_handle_mst_sideband_msg_ready_event`, and invoke DSC helpers from atomic validation. The header separates pre-validation (`pre_validate_dsc`) from final DC state computation (`compute_mst_dsc_configs_for_state`).

## Dependencies
The declarations require DRM MST concepts, AMD DM connector/display-manager types, and DC link/stream/state types. The header forward-declares AMD DM structures but expects included users to provide definitions for `dc_link`, `dc_state`, `dc_stream_state`, and DRM atomic types.

## Integration Points
It is included by MST implementation and other AMD DM atomic/link code that needs MST bandwidth or DSC decisions. The `dm_dp_mst_is_port_support_mode` API exposes MST end-to-end bandwidth validation to connector mode validation paths.

## Risks
The Synaptics detection macros index fixed bytes in branch names/vendor data and assume valid buffers. `struct dsc_mst_fairness_vars` is shared mutable state passed into allocation routines, so callers must size it for active streams and treat entries as output.

## Test/Build Signals
Header correctness is signaled by successful builds of AMD DM MST users under both FP and non-FP configurations. Runtime validation comes from MST connectors exposing modes, DSC decisions, and sideband event dispatch through the implementation file.
