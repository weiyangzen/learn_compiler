# Research: sources/linux/fs/ocfs2/cluster/quorum.c

## Purpose
This file implements OCFS2's in-kernel quorum decision logic. It tracks which nodes are heartbeating, which are network-connected, which nodes are in transitional hold states, and fences the local node when it loses quorum or when heartbeat disk writes time out.

## Important APIs and Data Structures
Public APIs are `o2quo_init()`, `o2quo_exit()`, `o2quo_hb_up()`, `o2quo_hb_down()`, `o2quo_hb_still_up()`, `o2quo_conn_up()`, `o2quo_conn_err()`, and `o2quo_disk_timeout()`. Static `struct o2quo_state` holds a spinlock, deferred work item, pending flag, heartbeating count and bitmap, connected count and bitmap, hold count and bitmap.

## Control Flow
Heartbeat-up and connection-up events add nodes to their respective bitmaps and set or clear a hold depending on whether the other channel has caught up. Heartbeat-down clears the heartbeat bitmap and releases any hold. Connection errors remove network connectivity and, if the node is still heartbeating, set a hold until heartbeat later declares it down or the caller reports it still up. `o2quo_hb_still_up()` marks a decision pending and clears the hold; if all holds drain, decision work runs.

The decision worker ignores cases where the local node is not heartbeating or only one node is heartbeating. For odd cluster sizes it requires connectivity to a majority. For even cluster sizes it requires at least half connectivity and, in the half-split case, reachability to the lowest-numbered active node. Fencing stops heartbeat regions and then either panics or emergency-restarts based on the cluster fence method. Disk write timeout fences immediately through the same path.

## Dependencies
The file depends on Linux workqueues, reboot/panic helpers, spinlocks, and bitmaps. Cluster dependencies include heartbeat stop-all-region support, nodemanager local node and fence method state, and masklog with `ML_QUORUM` prefix.

## Integration Points
Heartbeat calls `o2quo_hb_up()`, `o2quo_hb_down()`, and `o2quo_disk_timeout()`. O2net calls connection up/error and still-up hooks around peer connectivity state. Nodemanager provides the configured local cluster and fence method.

## Risks
Quorum decisions deliberately fence the local machine, so false positives are severe. Holds are critical to avoid racing heartbeat and network observations; leaking a hold can suppress decisions, while clearing too early can fence incorrectly. The logic assumes `o2nm_single_cluster` is valid when fencing and that fence methods are constrained to known enum values.

## Test and Build Signals
Build signals include linkage with heartbeat, nodemanager, and workqueue APIs. Runtime signals include no fencing for healthy majority connectivity, fencing when an odd majority is lost, even split resolution by lowest active node, delayed decisions while holds exist, and immediate fencing on disk timeout according to configured method.
