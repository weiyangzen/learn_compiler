# Research: sources/linux/drivers/infiniband/sw/rdmavt/mcast.c

## Purpose
This file implements multicast group management for rdmavt-backed QPs. It maintains per-port RB trees keyed by multicast GID, with RCU-protected lists of attached QPs.

## Important APIs/Data Structures
Public functions are `rvt_driver_mcast_init()`, `rvt_mcast_find()`, `rvt_attach_mcast()`, `rvt_detach_mcast()`, and `rvt_mcast_tree_empty()`. Internal structures include `struct rvt_mcast`, `struct rvt_mcast_qp`, `struct rvt_ibport` multicast tree, waitqueue, reference counter, and `n_mcast_grps_allocated`.

## Control Flow
Attach validates the QP, preallocates a multicast node and QP link, then `rvt_mcast_add()` either inserts a new RB-tree node, attaches to an existing matching MGID/MLID, treats duplicate QP attach as success, or rejects mismatched MLID/capacity exhaustion. Detach finds the MGID/MLID, removes the QP link with RCU deletion, waits for walkers, frees the link, and removes/frees the group if it was the last attachment. Find locks the tree, searches by MGID and LID, increments refcount on success, and returns the group.

## Dependencies
It depends on Linux RB trees, RCU lists, waitqueues, RDMA VT QP helpers `rvt_get_qp()`/`rvt_put_qp()`, and device/port locks from rdmavt.

## Integration Points
UD multicast send paths can use `rvt_mcast_find()` to walk attached QPs. RDMA core attach/detach multicast operations use the public attach/detach functions.

## Risks
Reference and waitqueue handling must match RCU readers; missed refcount drops can hang detach/free. The code permits one MLID with multiple MGIDs but rejects one MGID with multiple MLIDs. Capacity checks are enforced at group and per-group attachment levels.

## Test/Build Signals
Signals include attach/detach success, duplicate attach idempotence, rejection of invalid QPs or MGID/MLID mismatch, multicast tree empty after teardown, and no hangs waiting for refcounts.
