# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rep/neigh.c

## Purpose
Tracks neighbour entries used by representor tunnel encapsulation offloads and updates associated flows when neighbour MAC/reachability state changes.

## Important APIs/Data Structures
Uses `struct mlx5e_neigh_update_table` from representor private state with an rhashtable, RCU list, encap lock, delayed stats work, and netevent notifier. `struct mlx5e_neigh_hash_entry` holds neighbour key, device, refcount, encap list, and RCU/list nodes. Public APIs initialize/cleanup neighbour handling, lookup/create/release entries, and queue stats work.

## Control Flow
Init creates the rhashtable, list, lock, delayed stats work, computes sampling interval from ARP/ND delay-probe time, and registers a netevent notifier. Neighbour update events allocate work in atomic context, look up and hold the matching entry, hold the kernel neighbour, and queue work. Work copies neighbour MAC/state under neighbour lock, then under RTNL walks initialized encapsulations and calls `mlx5e_rep_update_flows()`. Stats work periodically iterates neighbour entries and updates flow used values.

## Dependencies
Depends on netevent, ARP/ND neighbour tables, RTNL, rhashtable, RCU lists, workqueues, flow counter sampling, `tc.h`, and representor tracepoints.

## Integration Points
`rep/tc.c` attaches encap entries to neighbour hash entries and updates flows when this file reports neighbour changes. Flow counter sampling interval is synchronized with neighbour delay-probe time.

## Risks
Lifetime is refcount plus RCU; lookups hold entries and releases remove from table/list on final put. Cleanup flushes the workqueue before destroying state, which is essential because queued update work owns neighbour and nhe references. Device changes are checked in work to avoid applying stale neighbour state.

## Test/Build Signals
Test ARP/ND resolution changes for tunnel offloads, delay-probe-time updates, encap attach/detach, cleanup with queued work, and stats refresh. Build depends on `CONFIG_MLX5_CLS_ACT` for real implementation.
