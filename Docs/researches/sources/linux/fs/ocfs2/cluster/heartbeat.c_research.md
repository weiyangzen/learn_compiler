# Research: sources/linux/fs/ocfs2/cluster/heartbeat.c

## Purpose
This file implements OCFS2 disk heartbeat. It manages heartbeat regions exposed through configfs, per-region kernel threads that read peer slots and write the local slot, global/local heartbeat modes, node-up/node-down callbacks, quorum-region tracking, write-timeout fencing escalation, debugfs visibility, and timeout negotiation over o2net.

## Important APIs and Data Structures
External APIs include `o2hb_init()`, `o2hb_exit()`, `o2hb_alloc_hb_set()`, `o2hb_free_hb_set()`, `o2hb_setup_callback()`, `o2hb_register_callback()`, `o2hb_unregister_callback()`, `o2hb_fill_node_map()`, `o2hb_check_node_heartbeating_no_sem()`, `o2hb_check_node_heartbeating_from_callback()`, `o2hb_stop_all_regions()`, `o2hb_get_all_regions()`, and `o2hb_global_heartbeat_active()`.

`struct o2hb_region` is the central region state: configfs item, block-device file, heartbeat thread, slot buffers/pages, live-node bitmap, global-region number, debugfs buffers, steady-state counters, generation, timeout work, negotiation state, and network handler list. `struct o2hb_disk_slot` tracks one node's raw on-disk block, last sequence/generation, and live-list membership. `struct o2hb_node_event` queues callback events. `struct o2hb_callback_func` instances are held in per-type callback lists. Global bitmaps track live nodes, allocated regions, live regions, quorum regions, and failed regions.

## Control Flow
Configfs creates heartbeat region items under the nodemanager cluster's heartbeat group. Region attributes set block size, start block, and slot count; writing `dev` opens the block device, validates geometry, allocates slot pages, seeds generation, reads initial slot state, starts an `o2hb_thread`, and waits until the region stabilizes or aborts.

Each heartbeat iteration builds the configured-node map, includes previously live nodes so stale live state can be cleared, reads relevant disk slots, checks that the local slot still contains the prior local write, prepares and submits the next local write, evaluates each node slot for live/dead transitions, waits for the write, and arms write/negotiation timers once the local slot was confirmed. Slot checking verifies CRC, tracks changed/equal samples, treats enough changes as node-up, treats enough equal samples or generation change as node-down, updates per-region and global live bitmaps, and queues serialized callbacks.

Write timeouts either mark a failed global-heartbeat region and fence only after enough quorum regions fail, or call quorum disk timeout directly. Negotiation timeout work asks the lowest live node to approve extending the timeout when all live nodes appear hung on the same region. Region removal stops the heartbeat thread, clears global region state, wakes any startup waiter, and drops the config item reference.

## Dependencies
The file depends on Linux configfs, debugfs, kthreads, block/bio APIs, workqueues, bitmaps, CRC32, random generation, and timing APIs. Cluster dependencies include nodemanager node lookup and configfs dependency pinning, o2net message handlers, quorum fencing hooks, public on-disk heartbeat block layout, and masklog tracing.

## Integration Points
`nodemanager.c` installs the heartbeat configfs group, initializes heartbeat at module load, and tears it down at exit. `tcp.c` registers heartbeat callbacks to drive network membership, and quorum logic receives node and disk-timeout events. DLM/userdlm users register dependent callbacks by region UUID or global mode; registration pins heartbeat regions while dependent users are active.

## Risks
Heartbeat correctness depends on strict timing and lock ordering across `o2hb_live_lock`, callback semaphore, configfs references, kthread stop, bio completion, and network negotiation. Incorrect dead-threshold configuration can cause premature fencing. Bad CRCs, duplicate node slots, stale local-slot writes, or generation mismatches are treated as serious membership signals. Global-heartbeat pinning and quorum-region transitions must stay consistent or mounted filesystems can lose their heartbeat backing while dependent users remain active.

## Test and Build Signals
Build coverage requires configfs, block bio APIs, o2net, nodemanager, quorum, and optional debugfs support. Runtime signals include creating/removing heartbeat regions through configfs, stable local and global heartbeat startup, node-up/down callbacks, debugfs live-node and region maps, timeout negotiation messages, region write-timeout behavior, and correct cleanup after aborted startup or node deletion.
