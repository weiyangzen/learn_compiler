# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/pedit.c

## Purpose
Parses TC pedit/mangle actions into mlx5e modify-header actions.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_pedit` and helper `mlx5e_tc_act_pedit_parse_action`. Uses `pedit_header_offsets[]`, `struct pedit_headers_action`, and `mlx5e_tc_mod_hdr_acts` through parse attributes.

## Control Flow
The parser maps pedit header type and offset to a supported header field, validates masks and offsets, records set/add modifications in parse attributes, and sets `MLX5_FLOW_CONTEXT_ACTION_MOD_HDR`. Unsupported headers or malformed offsets return extack errors.

## Dependencies
Includes VLAN definitions, `act.h`, `pedit.h`, `en/tc_priv.h`, and `en/mod_hdr.h`. Depends on Linux pedit action encoding and mlx5 modify-header allocation later in rule construction.

## Integration Points
Used directly for TC pedit and indirectly by VLAN rewrite helpers. Parsed header actions are later materialized into hardware modify-header objects.

## Risks
Header offset mapping must match both kernel header layouts and mlx5 hardware fields. Mask semantics are easy to invert incorrectly. Pedit actions can interact with checksum and VLAN rewrite requirements.

## Test/Build Signals
Build checks pedit and modify-header structures. Runtime signals include TC pedit offload for supported Ethernet/IP/TCP/UDP fields, extack rejection for unsupported fields, and packet header modifications matching software TC behavior.
