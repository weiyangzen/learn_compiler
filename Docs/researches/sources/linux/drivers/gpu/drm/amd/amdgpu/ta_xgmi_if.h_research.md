# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ta_xgmi_if.h

## Purpose
`ta_xgmi_if.h` defines the trusted-application ABI for XGMI topology discovery and configuration, including node/hive IDs, peer topology, peer link counts, and extended peer link port details.

## Important APIs/Data Structures
Command IDs are in `enum ta_command_xgmi`; response IDs use `RSP_ID_MASK` and `RSP_ID()`. Limits include 64 connected nodes and 8 ports per peer. `enum ta_xgmi_status` defines TA outcomes, and `enum ta_xgmi_assigned_sdma_engine` records SDMA sharing assignment. Main structs include `ta_xgmi_node_info`, `ta_xgmi_peer_link_info`, `ta_xgmi_extend_peer_link_info`, topology input/output structs, and top-level `ta_xgmi_shared_memory`.

## Control Flow
The host writes `cmd_id` and, for topology set/get commands, fills `xgmi_in_message`. The TA writes `resp_id`, `xgmi_status`, and command-specific output. Extended peer-link reads can be paged with `flag_extend_link_record`, while `caps_flag` advertises port-number support for extended link queries.

## Dependencies
The header depends on fixed-width integer types. At runtime it requires PSP TA transport and AMDGPU XGMI code that maps discovered topology to driver hive and peer-link models.

## Integration Points
AMDGPU XGMI support can use this ABI to initialize TA topology state, fetch the local node/hive IDs, publish peer node lists, and query link/port details for adjacent dies.

## Risks
Topology arrays are fixed at 64 nodes; callers must validate `num_nodes` before trusting TA output. Extended link records require correct flag sequencing when more than one page is needed. ABI layout changes can break firmware compatibility. The assigned SDMA enum includes `-1`, so signedness must be preserved.

## Test/Build Signals
Build checks structure visibility. Runtime validation should cover initialize, node/hive ID queries, set/get topology round trips, link count queries, extended link queries with and without port capability, and non-success status propagation.
