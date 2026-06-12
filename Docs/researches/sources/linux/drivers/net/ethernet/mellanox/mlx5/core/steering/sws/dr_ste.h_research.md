# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste.h

## Purpose
`dr_ste.h` defines the common interface between the Direct Rules steering core and hardware-format-specific STE implementations. It supplies shared constants, tag/mask helper macros, modify-header type enums, MPLS offsets, flex parser offset calculation, the `mlx5dr_ste_ctx` callback table, and context getter declarations.

## Important APIs/Data Structures
- Header constants identify IPv4/IPv6, TCP/UDP/SPI, VLAN types, common L2 header lengths, and MPLS field bit offsets.
- `DR_STE_SET_VAL`, `DR_STE_SET_TAG`, `DR_STE_SET_ONES`, `DR_STE_SET_TCP_FLAGS`, `DR_STE_SET_MPLS`, and `DR_STE_SET_FLEX_PARSER_FIELD` are used by format-specific builders to write tag fields and clear consumed match fields.
- `enum dr_ste_action_modify_type_l3` and `enum dr_ste_action_modify_type_l4` annotate modify-header field applicability.
- `dr_ste_calc_flex_parser_offset()` maps flex parser IDs to 32-bit slots inside an STE tag.
- `struct mlx5dr_ste_ctx` is the central vtable for builder initialization, STE getters/setters, action programming, modify-header operations, header insert/remove/reformat operations, and optional post-send preparation.

## Control Flow
The header does not execute logic directly, but it controls dispatch shape. Generic code calls wrapper functions in `dr_ste.c`; those wrappers populate common `mlx5dr_ste_build` fields and then call the corresponding callback in `mlx5dr_ste_ctx`. The active context is selected by steering format version and points to implementations such as v0, v1, v2, or v3.

Macros in this header intentionally clear mask or value fields after they are encoded into an STE tag. Matcher setup and rule construction later scan for leftover nonzero fields to reject unsupported or unconsumed match parameters.

## Dependencies
The header includes `dr_types.h` and relies on mlx5 generated field access macros through its users. It references Direct Rules structures including match parameters, domains, actions, STE builders, action attributes, modify fields, and hardware format constants.

## Integration Points
`dr_ste.c` consumes the context definition and exposes format-neutral wrappers. `dr_ste_v0.c` and other version files populate `mlx5dr_ste_ctx` with concrete callbacks. `dr_matcher.c` chooses which builder callbacks will be used, `dr_rule.c` invokes STE array construction, and action code uses the action and modify-header callbacks.

## Risks
The callback table is broad, and missing callbacks are only safe where generic code explicitly checks for `NULL`. Builder macros mutate their input specs, so callers must copy match parameters when the same data must be reused. Flex parser offset calculation assumes parser IDs are arranged in groups of four slots. Header constants must stay synchronized with firmware layout definitions and action encoding expectations.

## Test/Build Signals
Build signals include all format-specific context initializers satisfying this struct definition. Tests should compile all steering format variants, construct matchers that exercise every builder callback used by the active context, verify consumed-field clearing, validate flex parser offsets for parser IDs 0 through 7, and exercise optional callbacks such as Geneve TLV existence, modify-header pattern allocation, and post-send preparation on formats that implement them.
