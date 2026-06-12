# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste_v2.h

## Purpose
`dr_ste_v2.h` defines the v2 modify-header hardware field IDs and the v2 software-to-hardware modify-field mapping table. It lets the v2 steering context reuse v1 action construction code while substituting the field identifiers required by v2 hardware.

## Important APIs and Data Structures
- The anonymous enum defines `DR_STE_V2_ACTION_MDFY_FLD_*` constants for L2, source L2, L3, L4, IPv4, IPv6, TCP misc, config header, CQE metadata, general purpose metadata, and register fields.
- `dr_ste_v2_action_modify_field_arr[]` maps each supported `MLX5_ACTION_IN_FIELD_*` to a `struct mlx5dr_ste_action_modify_field` entry with `.hw_field`, `.start`, `.end`, and optional `.l3_type` or `.l4_type`.
- Supported fields include outer Ethernet addresses, EtherType, DSCP, TCP/UDP ports, TCP flags, TTL/hoplimit, IPv4/IPv6 addresses, metadata A/B/C registers, TCP sequence/ack, first VLAN ID, and EMD fields.

## Control Flow
The header has no executable control flow. At runtime, `dr_ste_v2.c` stores `dr_ste_v2_action_modify_field_arr` in `ste_ctx_v2.modify_field_arr`. Modify-header conversion logic uses the table to translate software fields into v2 hardware fields when creating SET/ADD/COPY actions.

## Dependencies
This header is included after `dr_ste_v1.h` in `dr_ste_v2.c`, so it relies on `struct mlx5dr_ste_action_modify_field`, `MLX5_ACTION_IN_FIELD_*`, and action modify type constants already being visible. It does not include its own dependencies.

## Integration Points
The primary integration point is `ste_ctx_v2` in `dr_ste_v2.c`. The table is consumed by shared modify-header conversion code through `struct mlx5dr_ste_ctx`, not by direct external calls. It is also indirectly tied to firmware modify-header command formats because the numeric `.hw_field` values are programmed into hardware actions.

## Risks
This file is purely data, but the data is hardware ABI. The v2 register field numbers differ from v1 for some metadata registers, so copying values between headers is unsafe without hardware confirmation. Missing an entry means the corresponding software modify field cannot be encoded for v2. Incorrect `.start`/`.end` or L3/L4 type metadata can make a syntactically valid rule rewrite the wrong packet bits.

## Test and Build Signals
Build signal is successful inclusion from `dr_ste_v2.c`. Runtime tests should create v2 modify-header actions for representative L2, IPv4, IPv6, TCP, UDP, VLAN, metadata, and EMD fields and verify packets or metadata are rewritten as expected. Negative tests should request unsupported fields and confirm they fail before programming invalid actions.
