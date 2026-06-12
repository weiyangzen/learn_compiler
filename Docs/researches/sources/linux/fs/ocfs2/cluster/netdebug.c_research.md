# Research: sources/linux/fs/ocfs2/cluster/netdebug.c

## Purpose
This file implements debugfs views for the OCFS2 cluster network layer when `CONFIG_DEBUG_FS` is enabled. It exposes active socket containers, send-tracking entries, per-socket statistics, and the connected-node bitmap for o2net diagnostics.

## Important APIs and Data Structures
Public debug hooks include `o2net_debug_add_nst()`, `o2net_debug_del_nst()`, `o2net_debug_add_sc()`, `o2net_debug_del_sc()`, `o2net_debugfs_init()`, and `o2net_debugfs_exit()`. Global lists track `struct o2net_send_tracking` and `struct o2net_sock_container` entries under `o2net_debug_lock`.

`struct o2net_sock_debug` stores the seq-file context for either detailed socket-container output or compact stats output. Debugfs files are `send_tracking`, `sock_containers`, `stats`, and `connected_nodes` under `o2net`.

## Control Flow
Networking code adds/removes send-tracking and socket-container objects to global debug lists. Opening a seq-file creates a dummy cursor object and links it into the relevant list so iteration can safely advance while holding the debug spinlock. Show callbacks print current send timing, task, node, message identifiers, socket addresses, krefs, handshake state, processing timers, or CSV stats. The connected-nodes file snapshots `o2net_fill_node_map()` into a page-sized buffer and serves it with `simple_read_from_buffer()`.

## Dependencies
The file depends on `CONFIG_DEBUG_FS`; when disabled, the whole implementation is compiled out. It uses debugfs, seq_file, kref, idr/list primitives, socket internals through `inet_sk`, o2net structures from `tcp_internal.h`, nodemanager names, and masklog with `ML_TCP` prefix.

## Integration Points
`tcp.c` calls the add/delete hooks as network messages and socket containers are created or destroyed, and module init/exit calls debugfs init/exit. User-space debugging tools can inspect the debugfs files to diagnose hung sends, connection state, and per-peer stats.

## Risks
The debug lists contain live networking objects, so iteration must hold `o2net_debug_lock` and cursor management must avoid use-after-free. Some timing and stats fields are zeroed when `CONFIG_OCFS2_FS_STATS` is disabled. Debug output reads socket internals that may be absent, so null checks around `sc_sock` are important.

## Test and Build Signals
Build signals include clean compilation both with and without `CONFIG_DEBUG_FS`, and optional stats fields with or without `CONFIG_OCFS2_FS_STATS`. Runtime signals include debugfs directory creation, stable reads while connections churn, meaningful send-tracking timestamps during blocked sends, and connected-node output matching o2net's live bitmap.
