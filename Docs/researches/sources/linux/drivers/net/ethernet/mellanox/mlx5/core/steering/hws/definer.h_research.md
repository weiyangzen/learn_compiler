# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/definer.h

## Purpose
`definer.h` declares the match-definer vocabulary and layout structures used by mlx5 HWS matchers to translate flow match masks and values into hardware STE tags. It is the local contract for selector limits, supported field names, high-level parser layouts, definer cache objects, and the exported definer helpers consumed by matcher/rule code.

## Important APIs/Data Structures
- `enum mlx5hws_definer_fname` enumerates every logical match field HWS can map, including outer/inner Ethernet, VLAN, IPv4/IPv6, L4, tunnel headers, flex parsers, registers, integrity bits, MPLS, IB, random number, packet type, and tunnel-header fields.
- `enum mlx5hws_definer_match_criteria`, `enum mlx5hws_definer_type`, and `enum mlx5hws_definer_match_flag` classify enabled match blocks, normal versus jumbo definers, and special protocol-dependent layout needs.
- `struct mlx5hws_definer_fc` describes one field copy operation from source match parameters into the destination tag, with source/destination offsets, masks, field name, and setter callbacks.
- `struct mlx5hws_definer` stores selector arrays, match mask, type, and firmware object ID. `struct mlx5hws_definer_cache` and `struct mlx5hws_definer_cache_item` describe cached definer reuse with refcounts.
- The many `mlx5_ifc_definer_hl_*_bits` structures describe the high-level hardware parser view used to locate fields in packets and metadata.
- Exported helpers include `mlx5hws_definer_create_tag`, `mlx5hws_definer_mt_init`, `mlx5hws_definer_mt_uninit`, `mlx5hws_definer_compare`, `mlx5hws_definer_get_obj`, `mlx5hws_definer_free`, and `mlx5hws_definer_calc_layout`.

## Control Flow
This header has no executable control flow beyond the inline `mlx5hws_definer_is_jumbo()`. Runtime flow is implied: matcher creation initializes match templates with `mlx5hws_definer_mt_init()`, rule creation calls `mlx5hws_definer_create_tag()` to fill STE tag bytes from match values, and matcher teardown releases cached/firmware definer state through `mlx5hws_definer_mt_uninit()`.

## Dependencies
The header depends on HWS rule tag layout through `struct mlx5hws_rule_match_tag`, on mlx5 PRM bitfield style, on Linux list support for caches, and on `struct mlx5hws_context` / `struct mlx5hws_match_template` declarations supplied by the internal HWS include graph.

## Integration Points
`matcher.c` uses definer initialization, comparison, and IDs while building RTCs and validating resize compatibility. `rule.c` uses field-copy metadata to build match tags. PRM command code uses the selector arrays and `obj_id` to program hardware definers.

## Risks
Selector-count constants (`DW_SELECTORS`, `BYTE_SELECTORS`, range and limited variants) are hardware constraints; adding fields without fitting those limits can force jumbo definers or fail layout calculation. The enum is broad and order-sensitive for code that indexes tables by field name. Bitfield layouts must stay aligned with firmware PRM definitions, so silent drift can produce incorrect matches.

## Test/Build Signals
Build coverage should compile all users that include `internal.h` and instantiate matchers. Functional signals include successful matcher creation for masks spanning normal and jumbo fields, correct resize definer comparison, and rule insertion that matches expected packets for tunnel, metadata, IPv6, and flex-parser fields.
