# Research: sources/linux/drivers/infiniband/hw/irdma/ws.c

## Purpose
This file manages Intel IRDMA work scheduler (WS) tree nodes for a VSI. It builds, modifies, and tears down the scheduler hierarchy that maps user priorities and traffic classes to RDMA queue-set handles.

## Important APIs/data structures
- `irdma_ws_add()` creates or reuses the root, VSI, and traffic-class leaf nodes for a user priority.
- `irdma_ws_remove()` removes a leaf only when its traffic class is no longer used by queued QPs.
- `irdma_ws_reset()` walks all user priorities and removes scheduler leaves.
- `struct irdma_ws_node` comes from `ws.h` and carries node IDs, parent/child links, TC, user priority, weight, LAN QoS handle, RDMA QS handle, and enable state.
- Internal helpers include `irdma_alloc_node()`, `irdma_free_node()`, `irdma_ws_cqp_cmd()`, `ws_find_node()`, `irdma_tc_in_use()`, and `irdma_remove_leaf()`.

## Control flow
`irdma_ws_add()` serializes on `vsi->dev->ws_mutex`, refuses TC changes in progress, creates a root node if needed, finds or creates a VSI parent node, then finds or creates a TC leaf. Leaf creation posts an add CQP command, calls `vsi->register_qset()`, enables the node with a modify command, and propagates the resulting QS/LAN handles to all user priorities sharing the same traffic class. Error paths delete newly created hardware nodes and free empty parents/root. Removal locks the same mutex, checks all priority queue lists for TC use, deletes the leaf, unregisters the LAN qset, and collapses empty parent/root nodes.

## Dependencies
The file depends on IRDMA device structures, CQP scheduler commands (`irdma_cqp_ws_node_cmd()`), WS node ID allocation helpers, Linux lists, kernel allocation, mutexes, and callbacks supplied by `struct irdma_sc_vsi`.

## Integration points
The WS tree is rooted at `vsi->dev->ws_tree_root`. Successful leaves update `vsi->qos[*].qs_handle`, `lan_qos_handle`, `l2_sched_node_id`, and `valid`. LAN integration occurs through `register_qset()` and `unregister_qset()`.

## Risks
Cleanup relies on callback and CQP command ordering; a failed modify after LAN registration must unregister before deleting the node. `irdma_tc_in_use()` locks only the requested priority mutex while scanning all QoS lists, so callers depend on higher-level WS serialization and QoS list discipline. `irdma_ws_reset()` repeatedly calls leaf removal while some priorities may share a TC, making valid-bit propagation important.

## Test/build signals
Build coverage requires the IRDMA objects that define VSI QoS, node IDs, and CQP WS commands. Runtime signals include debug messages for root/VSI/TC creation, nonzero `qs_handle` propagation, correct LAN qset registration, and no remaining `ws_tree_root` after the last TC is removed.
