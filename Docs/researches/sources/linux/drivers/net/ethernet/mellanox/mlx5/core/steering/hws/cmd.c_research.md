# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/cmd.c

## Purpose
`cmd.c` implements HWS-specific firmware command wrappers. It translates HWS attribute structures into mlx5 command mailboxes for flow tables, groups, FTEs, RTCs, STCs, STEs, definers, modify-header arguments/patterns, packet reformat objects, SQ state, generated WQEs, capabilities, and GVMI lookup.

## Important APIs and Data Structures
- Flow table APIs: create, modify, query, destroy.
- FTE APIs: `mlx5hws_cmd_set_fte()` and `mlx5hws_cmd_delete_fte()` program forwarding, packet reformat, encrypt/decrypt, and destination lists.
- `mlx5hws_cmd_forward_tbl_create()` composes a flow table, flow group, and FTE into a reusable forwarding table object; destroy unwinds in reverse order.
- RTC/STC/STE APIs create or destroy general objects; STC modify maps each HWS action type to the correct firmware STC parameter fields.
- Definer, modify-header argument, modify-header pattern, and packet reformat APIs allocate hardware objects used by action and definer code.
- `mlx5hws_cmd_generate_wqe()` asks firmware to generate a WQE and returns a CQE.
- `mlx5hws_cmd_query_caps()` fills the HWS capability structure by querying multiple HCA capability opmods.

## Control Flow
Most wrappers allocate or stack-initialize command input/output buffers, fill fields with `MLX5_SET()` and `MLX5_SET64()`, call `mlx5_cmd_exec*()`, and extract IDs from output on success. `mlx5hws_cmd_set_fte()` dynamically sizes the mailbox based on destination count and extended destination format, then iterates destinations and encodes per-destination fields.

STC modification first fills common STC fields, then delegates action-specific parameter encoding to `hws_cmd_stc_modify_set_stc_param()`. Capability query starts with general device caps, then general device 2, NIC flow table caps, optional WQE-based flow table caps, optional eswitch caps, and finally firmware/device attributes.

## Dependencies
The file depends on mlx5 command execution APIs, firmware IFC layout macros, mlx5 core logging, packet reformat command formats, vport GVMI lookup, and HWS context/table/action attribute types.

## Integration Points
Context open depends on `mlx5hws_cmd_query_caps()`. Definer cache creation uses definer create/destroy. Action code uses STC, argument, pattern, reformat, and forwarding table commands. Action STE pool creates RTCs and STCs. Debug queries flow table ICM roots. BWC complex modifies flow-table miss behavior for isolated tables.

## Risks
- Firmware layout packing is fragile; incorrect `MLX5_SET()` target or units, such as bytes vs words, can silently program wrong hardware state.
- `mlx5hws_cmd_set_fte()` must correctly choose normal vs extended destination sizes when packet reformat or eswitch-owner VHCA data is present.
- Header modify pattern creation clears action data for most action types before creating a pattern; incorrect exceptions would change modify-header semantics.
- Capability query does many sequential commands; partial failure leaves a partially filled caps structure but returns an error to context open.
- Some destroy helpers ignore destroy failures because they return void.

## Test/Build Signals
Signals include successful firmware object lifecycle under context/matcher/action tests, FTE creation with vport/TIR/table/sampler destinations, STC modify coverage for all supported action types, packet reformat lifecycle, generated WQE success status, debug flow-table query success, and capability fields matching expected device support.
