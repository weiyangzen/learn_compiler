# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_tc.c

## Purpose
This file implements the mlx5 Ethernet traffic-control offload engine. It translates Linux `cls_flower` and `matchall` requests into mlx5 flow steering rules for both NIC RX and E-Switch FDB namespaces, including chain/prio tables, counters, modify-header actions, tunnel decap/encap metadata, connection tracking integration, sample/meter post actions, hairpin forwarding, peer-device duplication, and skb metadata restore on RX.

## Important APIs/Data Structures
- `struct mlx5e_tc_table` owns per-netdev TC state: root/miss flow tables, `mlx5_fs_chains`, post-action context, TC rhashtable, modify-header table, hairpin table, netdevice notifiers, CT/mapping/action-stats handles, and debugfs state.
- `mlx5e_tc_attr_to_reg_mappings[]` maps logical TC metadata (`MAPPED_OBJ_TO_REG`, `TUNNEL_TO_REG`, CT zone/state/mark/labels, packet color) onto mlx5 metadata registers for match and rewrite operations.
- `struct mlx5e_tc_flow`, `struct mlx5_flow_attr`, and namespace-specific `esw_attr`/`nic_attr` carry parsed flower state, steering actions, counters, modify-header handles, branch/post-action state, offload flags, chain/prio, and destination tables.
- Public entry points include `mlx5e_configure_flower`, `mlx5e_delete_flower`, `mlx5e_stats_flower`, `mlx5e_setup_tc_block_cb`, `mlx5e_tc_nic_init`, `mlx5e_tc_esw_init`, `mlx5e_tc_update_skb`, and `mlx5e_tc_action_miss_mapping_get`.
- Rule insertion is abstracted by `mlx5_tc_rule_insert/delete` and `mlx5e_tc_rule_offload/unoffload`, which dispatch between NIC steering, E-Switch FDB steering, sampling, and meter post-processing.

## Control Flow
TC flower setup enters through `mlx5e_configure_flower`. It holds the E-Switch, checks duplicate cookies and IPsec ordering, calls `mlx5e_tc_add_flow`, inserts the resulting flow into the TC rhashtable, and releases the hold.

`mlx5e_tc_add_flow` chooses FDB mode when the E-Switch is in offloads mode, otherwise NIC mode. FDB setup allocates a flow, initializes `esw_attr`, parses flower keys through `parse_cls_flower`, augments CT matches, parses FDB actions, then calls `mlx5e_tc_add_fdb_flow`. NIC setup follows the same pattern with `nic_attr` and `parse_tc_nic_actions`, then installs a NIC rule.

Parsing proceeds through `__parse_cls_flower`: it validates supported dissector keys, handles tunnel devices and tunnel metadata mapping, selects inner versus outer headers, fills mlx5 match fields for VLAN, MAC, IP, TCP/UDP/ICMP, CT, MPLS constraints, and updates match levels. `parse_tunnel_attr` adds decap and tunnel register mapping where chain or action behavior requires it.

Offload commits create counters, attach modify headers, install steering rules via `mlx5_add_flow_rules` or `mlx5_eswitch_add_offloaded_rule`, and optionally split FDB forwarding rules. Deletion runs the inverse path: remove rhashtable entries, unoffload peer/slow-path rules, detach modify headers, destroy counters, drop CT state, put tunnel mappings, and free flow attributes once references drain.

## Dependencies
The file depends on Linux TC APIs (`flow_cls_offload`, `flow_rule`, `flow_action`), netdevice/vlan/bonding/tunnel helpers, rhashtable and refcounting, and mlx5 subsystems for flow steering, chains, E-Switch representors, tunnel encap, CT, mod headers, post actions, meters, sampling, devcom, LAG/multiport, and debugfs.

## Integration Points
- Kernel TC block callbacks route flower add/delete/stats and matchall requests to this file.
- NIC receive flow tables integrate with VLAN flow tables and `mlx5_fs_chains`.
- E-Switch FDB rules integrate with representor state, peer E-Switches, slow path, tunnel metadata registers, internal ports, CT, meters, sampling, and action-miss mappings.
- RX restore helpers interpret CQE metadata and update skb tunnel, CT, mark, chain, sample, and internal-port state.
- Netdevice notifier handling updates hairpin and peer-flow state when devices disappear or change.

## Risks
- The action and match parser is capability-sensitive; missing a firmware capability check can create unsupported steering rules.
- Register-bit packing is shared across tunnel, CT, chain, and skb restore paths, so layout changes can silently break metadata recovery.
- FDB peer-flow duplication and unready-flow handling depend on LAG/devcom ordering and correct cleanup under partial failure.
- Counter, modify-header, CT, meter, sample, tunnel mapping, and post-action resources are allocated in different phases; error paths must release exactly the resources acquired.
- Tunnel ECN, Geneve options, chain mapping, and decap behavior intentionally reject some software-valid cases; relaxing those checks requires hardware semantic validation.

## Test/Build Signals
Build coverage requires `CONFIG_MLX5_ESWITCH` and `CONFIG_MLX5_CLS_ACT`, with optional paths enabled by CT, tunnel, meter, sample, LAG, and IPsec configuration. Useful functional signals are successful `tc filter add/del` offload on NIC and representor devices, `tc -s filter show` counter updates, tunnel decap/encap chain tests, CT/action-miss restore tests, representor peer/LAG failover tests, and absence of leaked flow tables/counters after repeated add/delete cycles.
