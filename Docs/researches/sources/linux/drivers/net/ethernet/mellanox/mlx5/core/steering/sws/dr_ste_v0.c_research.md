# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v0.c

## Purpose
`dr_ste_v0.c` implements the ConnectX-5/v0 STE format backend for mlx5 software steering. It defines v0 lookup types, action encodings, modify-header field mappings, STE control-field setters/getters, action encoders, and tag builder callbacks for Ethernet, IPv4/IPv6, L4, tunnel, metadata, flex parser, GTP-U, and tunnel-header matches.

## Important APIs/Data Structures
- The exported entry point is `mlx5dr_ste_get_ctx_v0()`, which returns the static `ste_ctx_v0` callback table.
- `enum dr_ste_v0_entry_type`, action tunnel/type/modify-op enums, and `DR_STE_CALC_LU_TYPE` encode v0-specific hardware constants.
- `dr_ste_v0_action_modify_field_arr` maps software modify-header fields to v0 hardware fields, bit ranges, and optional L3/L4 type constraints.
- The v0 context provides builder callbacks, STE init and address setters/getters, RX/TX action setters, modify-header SET/ADD/COPY encoders, and L3 decap-list encoding.
- Numerous static `dr_ste_v0_build_*_tag()` and `*_init()` functions fill tags and masks for each lookup type.

## Control Flow
Builder init functions choose the v0 lookup type based on inner/outer and RX/TX direction, call the matching tag builder with the mask to build `sb->bit_mask`, convert that to a byte mask, and install the runtime tag builder. During rule construction, the runtime tag builder writes actual match values into the STE tag and clears consumed fields.

STE initialization writes v0 general control fields, entry type, lookup type, GVMI, and direction-specific metadata. Hit and miss setters encode ICM addresses into v0 hardware fields. Action programming builds action arrays from the action attributes, including VLAN push/pop, encapsulation, decapsulation, packet modification, counters, flow tags, and forwarding-related fields according to v0 capabilities.

The file ends by wiring all supported callbacks into `ste_ctx_v0`. Unsupported newer-format callbacks are left absent, so generic code must avoid or guard those paths for v0.

## Dependencies
The file depends on `dr_ste.h`, CRC32/types headers, mlx5 generated STE field layouts, Direct Rules action attributes, match parameter structures, software action field IDs, and common helper macros that write and clear tag fields.

## Integration Points
`dr_ste.c` selects this context for `MLX5_STEERING_FORMAT_CONNECTX_5` and dispatches all generic builder/action operations through it. `dr_matcher.c` requests builder types based on masks; this file provides the concrete v0 builders. `dr_rule.c` relies on the generated lookup type, byte mask, and tag functions when inserting rules. Action creation and modify-header paths use the v0 field map and action encoders.

## Risks
Every field offset and lookup type is hardware-format-specific; a wrong constant can produce rules that compile but match or modify the wrong packet fields. Builder functions mutate masks/values as they encode fields, so missing clears cause false unsupported-field failures while excessive clears can hide unimplemented matching. v0 lacks some callbacks used by newer formats, so capability checks in matcher selection must prevent unsupported masks from reaching null callbacks. Action encoders must respect v0 action ordering and size limits, especially when actions require extra STEs.

## Test/Build Signals
Build signals include successful compilation of all v0 field layout macros and the complete `ste_ctx_v0` initializer. Runtime tests should exercise ConnectX-5 steering rules for L2, IPv4, IPv6, TCP/UDP, MPLS, GRE, VXLAN-GPE/Geneve through flex parser support, GTP-U flex parser fields, metadata registers, source GVMI/QPN, tunnel header fields, and representative RX/TX actions including modify-header SET/ADD/COPY, VLAN, encapsulation, decapsulation, counters, and flow tags.
