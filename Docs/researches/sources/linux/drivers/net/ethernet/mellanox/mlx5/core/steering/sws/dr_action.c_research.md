# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_action.c

## Purpose
`dr_action.c` implements software steering (SWS) action creation, validation, STE action emission, and destruction. It translates user-visible DR actions into hardware STE attributes, firmware objects, modify-header ICM objects, packet reformat contexts, vport/table destinations, and auxiliary range/multidestination resources.

## Important APIs and Data Structures
- Public constructors include drop, destination table, firmware table, match range, multidestination table, counter, tag, sampler, packet reformat, VLAN pop/push, modify header, destination vport, and ASO flow meter actions.
- `mlx5dr_actions_build_ste_arr()` is the main action-to-STE compiler for a rule.
- `next_action_state` is a domain-specific action ordering state machine for NIC RX, NIC TX, FDB ingress, and FDB egress.
- Action payloads are allocated by `dr_action_create_generic()` using per-type `action_size[]`.
- Modify-header conversion uses SW action parsing helpers and hardware field metadata from `mlx5dr_ste_conv_modify_hdr_sw_field()`.

## Control Flow
Action construction validates domain/capability constraints, creates firmware or ICM backing resources when needed, initializes the action payload, and bumps domain/table/action reference counts as appropriate. Rule build iterates actions in order, populates `mlx5dr_ste_actions_attr`, checks duplicate counts and the action state machine, resolves final ICM destinations, handles checksum recalculation workarounds, and calls RX/TX STE context emitters. Destruction rejects still-referenced actions, frees backing objects by action type, decrements references, and releases nested actions for range or multidestination constructs.

## Dependencies
- Includes `dr_types.h` and `dr_ste.h`.
- Uses SWS command helpers for flow table queries, sampler queries, packet reformat, modify-header, and definers.
- Uses domain APIs for vport capabilities and checksum-recalculation tables.
- Uses STE context callbacks for action encoding, modify-header allocation, field conversion, and capability checks.
- Uses firmware helper functions `mlx5dr_fw_create_md_tbl()` and `mlx5dr_fw_destroy_md_tbl()`.

## Integration Points
- Rule creation calls `mlx5dr_actions_build_ste_arr()` after match STE construction.
- Table destination actions integrate with both SWS tables and firmware-owned flow tables.
- Vport actions depend on dynamic vport-cap caching in `dr_domain.c`.
- Range actions share definers through `dr_definer.c`.
- Modify-header actions integrate with ICM pools, pattern/argument managers, and optional single-action optimization.

## Risks
- The action state machine is large and domain-specific; missing a transition can reject valid flows or allow invalid hardware sequences.
- Reference-count correctness is critical for domain/table/action lifetime; multidestination and range actions contain nested references.
- Modify-header conversion has hardware limitations around field access pairs, L3/L4 type mixing, metadata register direction, and TTL checksum behavior.
- Firmware multidestination tables are created as backing resources and must be destroyed only after referenced actions are no longer in use.
- Packet reformat parameter validation depends on firmware capability fields and domain type.

## Test and Build Signals
- Build should catch enum/action-size drift and STE callback signature changes.
- Functional tests should cover legal and illegal action sequences per domain, all action constructors/destructors, and reference-busy destruction.
- Modify-header tests should cover SET/ADD/COPY, metadata register restrictions, TTL special handling, single-action optimization, and pattern/argument paths.
- FDB tests should cover vport, multidestination, range, sampler, and firmware table destinations.
