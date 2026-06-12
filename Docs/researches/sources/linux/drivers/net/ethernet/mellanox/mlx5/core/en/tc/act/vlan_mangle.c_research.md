# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan_mangle.c

## Purpose
Implements VLAN mangle/rewrite action support by translating VLAN VID updates into pedit modify-header actions.

## Important APIs and Data Structures
Exports `mlx5e_tc_act_vlan_add_rewrite_action` and defines `mlx5e_tc_act_vlan_mangle`. The rewrite helper builds a synthetic `FLOW_ACTION_MANGLE` for `vlan_ethhdr.h_vlan_TCI`, preserves priority, and invokes pedit parsing.

## Control Flow
Rewrite first verifies the flow matches an existing VLAN tag and that the requested priority matches the matched priority. It then encodes VID modification as a pedit action and sets `MLX5_FLOW_CONTEXT_ACTION_MOD_HDR`. The action parser calls this helper for VLAN mangle operations.

## Dependencies
Includes VLAN kernel definitions, `act.h`, `vlan.h`, and `en/tc_priv.h`. Depends on pedit parser, match header criteria/value accessors, and mlx5 modify-header action bits.

## Integration Points
Used by `vlan.c` to optimize VLAN pop+push into rewrite and by explicit VLAN mangle action dispatch. It feeds modify-header state consumed later during rule creation.

## Risks
Changing VLAN priority is explicitly unsupported; accepting it would produce wrong behavior. The helper requires VLAN protocol match criteria, so rules without VLAN matches must fail rather than writing unknown headers.

## Test/Build Signals
Build requires pedit helper declarations. Runtime signals include VLAN VID rewrite offloads, pop+push optimization, and extack rejection for missing VLAN match or priority change.
