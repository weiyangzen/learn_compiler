# Research: sources/linux/fs/ocfs2/cluster/nodemanager.h

## Purpose
This header defines the internal OCFS2 nodemanager structures and lookup/dependency APIs shared by heartbeat, network, quorum, and cluster management code.

## Important APIs and Data Structures
`enum o2nm_fence_method` names reset and panic fencing modes. `struct o2nm_node` stores configfs item state, node name, node number, IPv4 address/port, IP rbtree node, local flag, and attribute-set bitmap. `struct o2nm_cluster` stores the configfs group, local-node state, node lookup table, IP rbtree, network timeout settings, fence method, and configured-node bitmap.

Public APIs expose the current local node number, configured-node bitmap, lookup by node number or IP address, node reference helpers, and configfs dependency helpers for arbitrary items or the local node.

## Control Flow
Writers in `nodemanager.c` populate node and cluster structures through configfs. Readers use `o2nm_get_node_by_num()` or `o2nm_get_node_by_ip()` to take config item references, then release with `o2nm_node_put()`. Heartbeat and dependent users call dependency helpers to pin nodes or regions while active work requires them.

## Dependencies
The header includes the user/kernel nodemanager constants from `ocfs2_nodemanager.h` and Linux configfs/rbtree definitions. It depends on implementation in `nodemanager.c`.

## Integration Points
O2net uses node address and timing fields for peer connections. Heartbeat uses configured-node bitmaps, local node identity, and configfs dependency helpers. Quorum reads the cluster fence method through the exported singleton cluster pointer.

## Risks
The global `o2nm_single_cluster` exposes the one-cluster assumption to other modules. Consumers must respect reference ownership for returned nodes. The configured-node bitmap is a shared view protected by `cl_nodes_lock`; callers should use the exported copy helper rather than inspecting it directly.

## Test and Build Signals
Build signals include successful inclusion by heartbeat, tcp, and quorum code. Runtime signals include correct node lookup/refcount behavior, stable local node reporting before and after local attribute changes, and dependency pins preventing removal of active configfs items.
