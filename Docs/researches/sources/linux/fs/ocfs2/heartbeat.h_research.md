# Research: sources/linux/fs/ocfs2/heartbeat.h

## Purpose

`heartbeat.h` declares OCFS2 heartbeat and node-map helper APIs. It provides the interface used by cluster connection, recovery, and mount code to initialize node maps, react to node death, and access node bitmaps safely.

## Important APIs/Data Structures

- `ocfs2_init_node_maps` initializes node-map state in an `ocfs2_super`.
- `ocfs2_do_node_down` is the callback for a dead cluster node.
- `ocfs2_node_map_set_bit`, `ocfs2_node_map_clear_bit`, and `ocfs2_node_map_test_bit` are the public locked bitmap helpers.
- The functions operate on `struct ocfs2_super` and `struct ocfs2_node_map`.

## Control Flow

This header has no executable logic. Its declared functions are called during mount initialization, cluster heartbeat callbacks, and recovery bookkeeping.

## Dependencies

The header relies on including contexts to provide `struct ocfs2_super` and `struct ocfs2_node_map`. It does not include broader Linux or OCFS2 headers directly, keeping it as a narrow declaration boundary.

## Integration Points

`dlmglue.c` uses `ocfs2_do_node_down` as the cluster node-down callback. Recovery and mount paths use node-map initialization and bit helpers to track node-specific recovery state.

## Risks

Because node-map access is centralized here, callers should avoid open-coded bitmap operations that bypass the spinlock in `heartbeat.c`. Signature changes affect cluster connection and recovery code.

## Test/Build Signals

Compilation validates callback and helper declarations. Runtime signals include clean recovery after node death and consistent node-map state under concurrent set, clear, and test operations.
