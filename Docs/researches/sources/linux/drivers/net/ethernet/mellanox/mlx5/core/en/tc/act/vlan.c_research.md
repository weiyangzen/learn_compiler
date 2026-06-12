# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan.c

## Purpose
Implements VLAN push, pop, VLAN ETH push/pop, VLAN-device adjustment, and prio-tag rewrite handling for mlx5e TC actions.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_vlan` and exports `mlx5e_tc_act_vlan_add_push_action` and `mlx5e_tc_act_vlan_add_pop_action` for mirred VLAN-device handling. It updates `mlx5_esw_flow_attr` VLAN arrays, total VLAN depth, Ethernet push addresses, and action bits.

## Control Flow
Parsing validates VLAN depth and firmware VLAN action support, then applies pop, push, pop-ETH, or push-ETH semantics. A pop followed by push is optimized into a VLAN rewrite through `vlan_mangle.c`/pedit. Post-parse replaces VLAN pop with prio-tag rewrite when firmware requires priority tags.

## Dependencies
Includes VLAN kernel helpers, `act.h`, `vlan.h`, and `en/tc_priv.h`. Depends on eswitch VLAN capabilities, pedit rewrite helper, and flow match header accessors.

## Integration Points
Used directly for TC VLAN actions and indirectly by `mirred.c` when output or filter devices are VLAN devices. It coordinates with MPLS L3/L2 decap state through ETH push/pop flags.

## Risks
VLAN depth is limited by hardware. VLAN pop+push rewrite requires an existing VLAN protocol match. Prio-tag firmware mode changes action semantics in post-parse, so tests must cover capability variants.

## Test/Build Signals
Build checks VLAN helper and pedit helper declarations. Runtime signals include VLAN push/pop offloads, VLAN subinterface forwarding, pop+push rewrite, prio-tag mode, and extack rejection beyond supported VLAN depth.
