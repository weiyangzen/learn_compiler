# Research: sources/linux/fs/ocfs2/heartbeat.c

## Purpose

`heartbeat.c` keeps OCFS2 node maps initialized and updated, and dispatches node-down events into recovery. It is a small bridge between cluster heartbeat callbacks and OCFS2 recovery/node-map state.

## Important APIs/Data Structures

- `ocfs2_node_map_init` initializes an `ocfs2_node_map` with `OCFS2_NODE_MAP_MAX_NODES` and clears its bitmap.
- `ocfs2_init_node_maps` initializes `osb->node_map_lock` and the recovering-orphan-directories node map.
- `ocfs2_do_node_down` is the heartbeat node-death callback registered with cluster connection setup.
- `ocfs2_node_map_set_bit`, `ocfs2_node_map_clear_bit`, and `ocfs2_node_map_test_bit` provide locked bitmap access.

## Control Flow

Mount initialization calls `ocfs2_init_node_maps`. A node-down callback rejects the local node with `BUG_ON`, traces the event, ignores callbacks that arrive before a cluster connection is established, and otherwise starts recovery for the dead node with `ocfs2_recovery_thread`.

Node-map mutation helpers special-case `-1` for set and clear, validate upper bounds with `BUG_ON`, take `osb->node_map_lock`, modify the bitmap, and release the lock. Test validates the bit index, logs and bugs on out-of-range access, then returns the bit value under the same spinlock.

## Dependencies

This file depends on Linux bitmap and spinlock behavior, cluster mask logging, and OCFS2 recovery/journal code. It uses `ocfs2_super`, `ocfs2_node_map`, `OCFS2_NODE_MAP_MAX_NODES`, and tracepoints from OCFS2 headers.

## Integration Points

`dlmglue.c` registers `ocfs2_do_node_down` during `ocfs2_cluster_connect`. Recovery code consumes node-down events and node maps. Other OCFS2 code uses the node-map helpers to track mounted, recovering, and orphan-directory recovery state.

## Risks

The `-1` special case is explicitly called out as a temporary accommodation; callers passing invalid negative values other than `-1` would not be handled. Out-of-range indexes trigger `BUG`, so callers must validate node numbers. Ignoring node-down before `osb->cconn` is intentional but depends on later slot checks detecting missed deaths.

## Test/Build Signals

Build signals include successful compilation with heartbeat and journal recovery enabled. Runtime signals include recovery starting when a remote node dies, no recovery for local-node callbacks, correct bitmap updates under concurrent access, and proper handling of node-down notifications during early mount before cluster connection completion.
