# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_fs.c

## Purpose

`en_fs.c` owns the mlx5e receive flow-steering core for the Ethernet driver. It allocates the per-netdev steering object, creates and destroys the base NIC receive flow tables, maintains L2 and VLAN steering rules, programs traffic type classifier (TTC) tables, synchronizes netdev address/VLAN state with firmware, and exposes accessor functions used by feature-specific steering modules.

## Important APIs and Data Structures

- `struct mlx5e_flow_steering`: central state object containing mlx5 core device pointer, flow namespaces, TTC and inner TTC tables, L2 table, VLAN table, promiscuous table, optional RXNFC ethtool steering, TC table, ARFS tables, TLS/UDP/ANY/PTP steering pointers, debugfs root, and flags such as `state_destroy` and `vlan_strip_disable`.
- `struct mlx5e_vlan_table`: VLAN flow table plus active C-tag/S-tag bitmaps, per-VID rule handles, untagged/any-VLAN/trap rules, and `cvlan_filter_disabled`.
- `struct mlx5e_l2_hash_node`: hash-list node used while reconciling unicast/multicast netdev address lists with installed L2 rules.
- L2/VLAN rule helpers: `mlx5e_add_l2_flow_rule`, `mlx5e_del_l2_flow_rule`, `mlx5e_add_vlan_rule`, `mlx5e_fs_del_vlan_rule`, `mlx5e_fs_vlan_rx_add_vid`, `mlx5e_fs_vlan_rx_kill_vid`, trap add/remove helpers, and CVLAN filter enable/disable helpers.
- Lifecycle APIs: `mlx5e_fs_init`, `mlx5e_fs_cleanup`, `mlx5e_create_flow_steering`, `mlx5e_destroy_flow_steering`, `mlx5e_create_ttc_table`, `mlx5e_destroy_ttc_table`, and many `mlx5e_fs_get_*` / `mlx5e_fs_set_*` accessors.

## Control Flow

`mlx5e_fs_init()` allocates `struct mlx5e_flow_steering`, records the mlx5 core device and destroy-state flag, conditionally allocates VLAN and TC support according to profile feature caps, allocates ethtool RXNFC steering when enabled by configuration, and creates a debugfs `fs` directory. `mlx5e_fs_cleanup()` reverses those allocations and removes debugfs.

`mlx5e_create_flow_steering()` obtains the kernel RX flow namespace, stores it in the steering object, creates ARFS tables if requested, creates inner TTC when supported, creates the outer TTC table, creates the L2 table, creates the VLAN table, allocates PTP RX steering, and initializes ethtool steering. Each failure path tears down only the layers already created. `mlx5e_destroy_flow_steering()` frees PTP, VLAN, L2, TTC, inner TTC, ARFS, and ethtool steering.

Traffic classification is layered. VLAN table rules forward accepted traffic to the L2 table; L2 rules forward accepted MAC traffic to the TTC table; TTC entries forward traffic by protocol to direct or RSS TIRs from `mlx5e_rx_res`. If tunnel inner flow tables are supported, the outer TTC can forward tunnel traffic to an inner TTC table. IPsec RSS is enabled only when the required match fields are supported.

VLAN handling keeps bitmaps of active C-tag and S-tag VIDs. Adding a C-VLAN sets the bitmap, updates the firmware vport VLAN list, and installs a specific VLAN flow rule. Adding an S-VLAN installs an S-tag rule and refreshes netdev features. Deletion clears the bitmap, removes the rule, and updates firmware or features as needed. CVLAN filtering can be disabled by adding "any C-tag" acceptance rules, while promiscuous mode affects whether those any-VID rules need to be present.

L2 address handling reconciles netdev unicast and multicast lists with internal hash tables. `mlx5e_fs_set_rx_mode_work()` determines requested promiscuous, all-multicast, and broadcast state, creates or destroys the promiscuous table, adds or deletes allmulti/broadcast rules, applies netdev address list deltas, and updates the vport context. Uplink representors skip the normal promisc/allmulti table path and only handle address lists plus vport context.

## Dependencies

- mlx5 flow steering core: namespaces, flow tables, flow groups, flow rules, destinations, TTC creation/destruction, match parameter macros, and NIC receive table capabilities.
- mlx5 firmware/vport APIs: `mlx5_modify_nic_vport_vlans`, vport address list updates, promiscuous/allmulti handling, MPFS helpers, and capability checks.
- mlx5e modules: TC table allocation, ARFS, ethtool RXNFC steering, PTP RX steering, TLS accel, UDP/ANY steering, tunnel support, RX resources, profile feature caps, and netdev private state.
- Linux networking primitives: netdev address lists, VLAN protocol constants, bitmaps, hlist/list helpers, debugfs, work structs, and netdev feature updates.

## Integration Points

- The netdev open/setup path calls `mlx5e_create_flow_steering()` after RX resources exist, and teardown calls `mlx5e_destroy_flow_steering()`.
- VLAN netdev callbacks call `mlx5e_fs_vlan_rx_add_vid()` and `mlx5e_fs_vlan_rx_kill_vid()` to keep hardware rules and vport VLAN lists in sync.
- RX mode work calls `mlx5e_fs_set_rx_mode_work()` from netdev address/promisc/allmulti changes.
- `en_fs_ethtool.c` receives its `struct mlx5e_ethtool_steering` through `mlx5e_fs_get_ethtool()` and is initialized/cleaned by this file during flow-steering lifecycle.
- TC, ARFS, PTP, TLS, UDP, and ANY modules store feature-specific steering state through the accessor functions in the bottom of this file.
- The L2/VLAN trap helpers provide hooks for devlink trap or diagnostic paths that redirect otherwise matched traffic to a specific TIR with a flow tag.

## Risks

- Flow table creation and teardown order is important. VLAN rules point to L2, L2 rules point to TTC, and outer TTC can point to inner TTC; destroying in the wrong order can leave dangling hardware destinations.
- `mlx5e_destroy_vlan_table()` assumes `fs->vlan` exists and calls rule deletion before table destruction. Profile combinations without VLAN support must avoid paths that dereference `fs->vlan`.
- The vport VLAN list is capped by firmware capability. If active VLAN count exceeds the limit, the code warns and truncates the list, so software bitmaps and firmware filters can intentionally diverge.
- Address-list reconciliation uses hash buckets keyed by the last MAC byte and action markers. Bugs in add/delete reconciliation can leak rules or drop traffic for specific unicast/multicast addresses.
- `state_destroy` gates RX mode programming. Incorrect state during teardown can race with set-rx-mode work or leave promisc/allmulti/broadcast state inconsistent.
- Promiscuous mode and CVLAN stripping have a documented interaction where S-tagged traffic may be dropped when C-tag stripping is enabled; changes around VLAN/promisc behavior need hardware-level validation.
- Conditional compilation for RXNFC, ARFS, TLS, and profile features means some accessors or allocation paths are stubs in certain builds.

## Test/Build Signals

- Build signals include successful compilation with and without `CONFIG_MLX5_EN_RXNFC`, `CONFIG_MLX5_EN_ARFS`, and `CONFIG_MLX5_EN_TLS`, plus profile configurations that disable VLAN or TC features.
- Flow-steering lifecycle tests should cover every failure point in `mlx5e_create_flow_steering()` and verify cleanup of ARFS, inner TTC, TTC, L2, VLAN, PTP, and ethtool steering.
- Runtime tests should cover VLAN add/delete for 802.1Q and 802.1AD, VLAN limit truncation, promisc/allmulti toggling, broadcast rule behavior, netdev unicast/multicast list churn, CVLAN filter disable/enable, and representor-specific RX mode handling.
- Hardware validation should confirm packet paths through VLAN -> L2 -> TTC -> TIR, tunnel traffic through inner TTC, IPsec RSS when supported, and trap-rule forwarding with expected flow tags.
- Useful failure signals are `fs_err`/`fs_warn` messages, WARNs in duplicate VLAN/rule handling, leaked flow table objects on teardown, and traffic drops after RX mode or VLAN transitions.
