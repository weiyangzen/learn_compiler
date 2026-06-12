# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_ct.c

## Purpose
Implements mlx5 TC connection-tracking offload. It translates `tc ct` matches/actions and netfilter flow-table callbacks into hardware flow tables, register writes, NAT modify-header actions, post-action jumps, and restore-cookie handling for packets that return to software.

## Important APIs/Data Structures
Key public entry points are `mlx5_tc_ct_init`, `mlx5_tc_ct_clean`, `mlx5_tc_ct_match_add`, `mlx5_tc_ct_match_del`, `mlx5_tc_ct_parse_action`, `mlx5_tc_ct_flow_offload`, `mlx5_tc_ct_delete_flow`, `mlx5e_tc_ct_restore_flow`, `mlx5_tc_ct_add_no_trk_match`, and `mlx5e_tc_ct_is_valid_flow_rule`.

`struct mlx5_tc_ct_priv` owns the global CT state: CT and CT-NAT tables, flow-steering provider, zone and label mappings, tuple hash tables, a per-zone hash, control mutex, tuple spinlock, ordered workqueue, and debugfs counters. `struct mlx5_ct_ft` is a per-zone flow-table callback object with pre-CT tables and a per-zone `ct_entries_ht`. `struct mlx5_ct_entry` represents an offloaded netfilter flow, keyed by cookie and by original/NAT tuple, with optional counter and two zone rules. `struct mlx5_ct_tuple` normalizes IPv4/IPv6, protocol, ports, and CT zone. `struct mlx5_ct_counter` wraps dedicated or shared flow counters.

## Control Flow
Initialization checks post-action and eswitch capabilities, creates zone/label mapping contexts, allocates global CT and CT-NAT tables, installs the CT-NAT miss rule into the regular CT table, initializes rhashtables and workqueue, selects the CT flow-steering backend, and creates debugfs counters.

TC match parsing maps `FLOW_DISSECTOR_KEY_CT` state, zone, mark, and labels into mlx5 metadata registers. `mlx5_tc_ct_parse_action` records CT action state on the flow attribute, including zone, NAT, clear, force, and flow-table metadata. `mlx5_tc_ct_flow_offload` registers or reuses a per-zone `mlx5_ct_ft`, allocates an action-miss mapping, sets metadata registers, and forwards either to the global CT/CT-NAT table or to per-zone pre-CT tables for nonzero chains.

Netfilter offload callbacks enter through `mlx5_tc_ct_block_flow_offload`. Adds parse the flow rule into an original tuple, derive a NAT tuple from mangle actions, insert cookie and tuple records under `ht_lock`, allocate counters, and create one or two hardware rules. Updates refresh existing rule actions or remove stale entries after failure. Deletes remove the cookie entry and drop a reference so async cleanup can delete rules and mappings. Stats callbacks query mlx5 counters and feed `flow_stats_update`.

Restore flow takes the zone-restore mapping from hardware metadata, reconstructs a tuple from the SKB, looks up the CT entry, and calls `tcf_ct_flow_table_restore_skb` with the stored restore cookie.

## Dependencies
Depends on netfilter conntrack and flowtable APIs, TC flower/action dissectors, mlx5 flow tables/chains, CT flow-steering provider implementations, modify-header mapping helpers, post-action infrastructure, rhashtable/xarray/refcount/workqueue primitives, and debugfs. It also uses representor and tunnel helpers to derive flow source metadata.

## Integration Points
`en_tc` calls this file when parsing CT matches/actions and when offloading or deleting a flow attribute. Netfilter flowtable offload callbacks feed established flows into the mlx5 CT tables. Register mappings defined in `tc_ct.h` are consumed by restore, match, and action paths. Post-action tables carry actions after the CT stage. The TC restore path uses metadata populated by hardware to restore SKB conntrack context.

## Risks
Correctness depends on strict lock/refcount ordering across per-zone hash entries, tuple hashes, ordered work, and netfilter callbacks. NAT support is limited to recognized pedit mangle offsets and may reject unsupported protocol/header combinations. Label compression stores labels through a mapping ID, so mapping lifetime must match flow lifetime. Hardware capability checks are essential because CT requires register writes plus table forwarding. CT restore drops packets when zone mapping or tuple lookup fails, and debugfs `rx_dropped` is the only visible signal in this file.

## Test/Build Signals
Build coverage requires `CONFIG_MLX5_TC_CT`; the header provides stubs otherwise. Runtime signals include debugfs `ct/offloaded` and `ct/rx_dropped`, netdev debug/warn messages for unsupported CT rules, netfilter flowtable offload add/delete/stats behavior, and TC flower tests using CT state, zones, NAT, marks, labels, clear, and restore paths.
