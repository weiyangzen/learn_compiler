# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/htb.c

## Purpose
Implements the mlx5e software and firmware control path for HTB qdisc offload. It keeps a classid-to-QoS-node hash, allocates compact QoS queue IDs for leaf classes, creates/destroys firmware QoS nodes, and coordinates netdev queue selection through `mlx5e_selq`.

## Important APIs/Data Structures
`struct mlx5e_htb` owns the hash table, qid bitmap, device/netdev/private pointers, and selected-queue state. `struct mlx5e_qos_node` stores classid, parent, rate, bandwidth share, firmware node id, and qid. Public operations include leaf allocation, leaf-to-inner conversion, deletion, last-child collapse, node modification, leaf enumeration, and classid-to-txq lookup.

## Control Flow
`mlx5e_htb_init()` creates the root through `mlx5e_htb_root_add()`, which prepares HTB queue selection, allocates QoS SQ storage if the device is open, creates the root software node, creates the firmware root, and applies selector state. Leaf creation finds an unused qid, creates a software leaf, converts rate/ceil into firmware fields, creates a firmware leaf, and opens/activates a QoS SQ when channels are open. Delete paths deactivate and close SQs, destroy firmware nodes, delete software nodes under RCU, and compact qids by moving the highest leaf into the deleted qid slot.

## Dependencies
Depends on Linux TC HTB offload commands, `en.h`, `en/htb.h`, `en/qos.h`, firmware QoS helpers from `../qos.h`, RCU hash/list primitives, and mlx5e queue lifecycle helpers.

## Integration Points
Called by `mlx5e_htb_setup_tc()` in `qos.c`; datapath queue selection calls `mlx5e_htb_get_txq_by_classid()`. Queue lifecycle integrates with `mlx5e_open_qos_sq()`, `mlx5e_activate_qos_sq()`, qdisc reset, and netdev real queue updates.

## Risks
The qid compaction path is concurrency-sensitive: it temporarily marks nodes as inner, resets qdiscs, and relies on `synchronize_net()`/RCU to avoid stale queue selection. Firmware destroy failures are often logged as non-fatal, so partial hardware cleanup can leave diagnostic-only drift. Rate conversion maps unlimited/over-parent shares to zero, so parent ceil changes must update children.

## Test/Build Signals
Build coverage requires `CONFIG_MLX5_CORE_EN` with HTB offload support. Runtime signals include `tc qdisc` HTB create/modify/delete, extack messages on firmware failures, `qos_dbg/qos_warn`, and queue count changes after leaf operations.
