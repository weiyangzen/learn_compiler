# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5dr.h

## Purpose
`mlx5dr.h` is the public internal API for mlx5 direct-rule software steering. It exposes opaque domain/table/matcher/rule/action objects and creation/destruction helpers used by the flow-steering adapter and other mlx5 core code.

## Important APIs and Data Structures
- Domain APIs: `mlx5dr_domain_create()`, `mlx5dr_domain_destroy()`, `mlx5dr_domain_set_peer()`, and sync flags.
- Table APIs: `mlx5dr_table_create()`, `mlx5dr_table_destroy()`, `mlx5dr_table_get_id()`, `mlx5dr_table_get_from_fs_ft()`, and `mlx5dr_table_set_miss_action()`.
- Matcher and rule APIs: `mlx5dr_matcher_create/destroy()` and `mlx5dr_rule_create/destroy()`.
- Action APIs create destinations, vports, firmware flow tables, drop, tag, sampler, counter, modify header, packet reformat, VLAN pop/push, multi-destination table, range destination, and ASO actions. `mlx5dr_action_destroy()` releases them.
- `struct mlx5dr_match_parameters` carries firmware/device-format match buffers.
- `struct mlx5dr_action_dest` couples a terminal destination action with an optional reformat action for multi-destination flows.
- ICM buddy structures and `mlx5dr_buddy_*` declarations expose allocator helpers used by steering memory management.

## Control Flow
This header does not implement control flow. It defines the lifecycle order expected by callers: create a domain, create tables, create matchers, create rules with ordered actions, then destroy rules, matchers, tables, actions, and the domain in dependency order. Action objects are refcounted internally, so table miss actions and rules can hold references.

## Dependencies
The header forward-declares DR objects and uses `struct mlx5_core_dev`, `struct mlx5_flow_table`, and kernel integer types through includers. It does not include heavy private steering internals, keeping the API opaque.

## Integration Points
`fs_dr.c` is the main user, translating generic flow steering into this API. `dr_table.c` implements the table functions declared here. Other steering files implement domain, matcher, rule, action, and buddy functions. Packet reformat and modify-header generic resources store `mlx5dr_action` pointers created through this API.

## Risks
The API is intentionally low-level and ownership-sensitive. Callers must destroy actions they create unless ownership is transferred or refcounted by a table/rule. `mlx5dr_match_parameters` expects device-format buffers, so wrong sizing or host-format data produces invalid matches. Multi-destination action ordering and reformat coupling must match what rule creation supports. Opaque types reduce compile-time visibility into misuse.

## Test and Build Signals
Build signal is successful linkage of all declared APIs when SW steering is enabled. Runtime lifecycle tests should create and destroy every object class, build rules with representative actions, set table miss actions, create multi-destination and vport reformat rules, and validate cleanup order. ABI-style compile tests should ensure consumers can include this header without private direct-rule headers.
