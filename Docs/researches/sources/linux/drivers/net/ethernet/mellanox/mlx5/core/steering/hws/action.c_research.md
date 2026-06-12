# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action.c

## Purpose
This file implements Hardware Steering (HWS) action creation, destruction, STC allocation, shared/default STC management, action-combination validation, reformat/modify-header argument handling, range/sampler/destination-array helpers, and action-template processing into WQE setter sequences.

## Important APIs/Data Structures
Important public APIs include `mlx5hws_action_type_to_str()`, `mlx5hws_action_get_type()`, `mlx5hws_action_get_dev()`, `mlx5hws_action_check_combo()`, `mlx5hws_action_alloc_single_stc()`, `mlx5hws_action_free_single_stc()`, many `mlx5hws_action_create_*()` constructors, `mlx5hws_action_destroy()`, `mlx5hws_action_get_default_stc()`, `mlx5hws_action_put_default_stc()`, `mlx5hws_action_prepare_decap_l3_data()`, `mlx5hws_action_template_process()`, `mlx5hws_action_template_create()`, and `mlx5hws_action_template_destroy()`. Central structures are `struct mlx5hws_action`, command STC modify attributes, pool chunks, shared/default STC objects in context common resources, reformat/modify-header argument objects, destination arrays, range action tables, and action-template setters.

## Control Flow
Action creation starts with validation that HWS FDB flags and eswitch-manager support match the requested action. Constructors fill action-specific fields, allocate STCs through `hws_action_create_stcs()`, and allocate extra resources such as argument objects, modify-header patterns, forward tables, definers, RTCs, or shared STCs. STC allocation takes `ctx->ctrl_lock`, allocates a pool chunk, applies table-specific fixups for FDB TX/RX or mirror objects, modifies the base and mirror STCs when needed, and unwinds to drop actions on failure. Destroy dispatches by action type to free STCs, shared STCs, arguments, patterns, forward tables, range RTCs/definers, and nested hit actions.

## Dependencies
The file depends on HWS context, command, pool, table, send queue, pattern, argument, definer, and rule data structures from `internal.h`. It uses mlx5 firmware STC action types, flow table and destination constants, ASO meter definitions, kernel allocation helpers, mutexes, endian helpers, and command helpers for STC, RTC, packet reformat, and forward-table management.

## Integration Points
HWS rule creation consumes action templates and rule actions whose setters are prepared here. HWS context initialization uses default STCs and shared STCs. Higher-level steering code constructs destination table/drop/vport/counter/tag/modify/reformat/VLAN/range/sampler actions through this file before installing rules.

## Risks
Resource ownership is complex: many actions allocate multiple STCs plus optional shared STCs, arg objects, pattern IDs, forward tables, RTCs, and definers. Error unwind and destroy paths must match constructors exactly. Action order validation is table sensitive and rejects invalid user sequences; mistakes can create firmware-incompatible WQE layouts. FDB mirror STC fixups have special semantics for uplink, tag, allow, and STE table actions. Modify-header and reformat paths depend on word alignment, NOP insertion, max action counts, and shared versus per-rule argument writes.

## Test/Build Signals
Build coverage must include HWS steering. Runtime validation should cover every action constructor/destructor, invalid action combinations, FDB mirror behavior, default/shared STC reference counts, single and multi-action modify headers, shared and per-rule reformat data, double VLAN pop shared STC, destination arrays, packet-length range action table creation, sampler forwarding, action-template processing, and queue dependency flags for per-rule argument writes.
