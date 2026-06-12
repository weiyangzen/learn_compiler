# Research: sources/linux/net/hsr/hsr_framereg.c

## Purpose
Maintains HSR/PRP node databases, self-node identity, duplicate discard state, supervision-frame node merging, address substitution, node pruning, and node data export.

## Important APIs/Data Structures
- `struct hsr_node` and `struct hsr_seq_block` are defined in `hsr_framereg.h`.
- Node databases are RCU lists protected by `hsr->list_lock`.
- Duplicate discard uses an xarray of sequence-number blocks backed by a fixed ring buffer `block_buf`.
- Public helpers include node creation/deletion, source lookup, supervision handling, address substitution, ingress/outgoing registration, prune timers, and netlink data retrieval.

## Control Flow
Self-node helpers install/remove an RCU-protected `hsr_self_node`. `hsr_get_node()` searches node and proxy databases for source MAC A/B, detects SAN frames, and creates a node when needed. `hsr_add_node()` initializes timestamps, duplicate bitmap storage, SAN flags, and inserts under lock while checking duplicates.

Duplicate detection splits sequence space into 128-bit blocks. `hsr_get_seq_block()` loads or creates a block, expires old blocks, reuses fixed buffer slots, and stores active blocks in an xarray. `hsr_check_duplicate()` sets the sequence bit per outgoing port and reports duplicates. HSR maps port A/B to separate bitmaps; PRP only checks slave-to-master delivery.

`hsr_handle_sup_frame()` parses supervision payloads, identifies MAC address A, creates or finds the real node, optionally handles RedBox TLVs, merges timestamps and sequence blocks from a temporary B-address node into the real node, records B-port, and removes the old node. Prune timers detect stale/lost nodes, report ring errors/node-down events, remove old nodes with RCU freeing, and rearm themselves.

## Dependencies
- HSR netlink notifications `hsr_nl_ringerror()` and `hsr_nl_nodedown()`.
- Packet layout helpers and constants from `hsr_main.h`.
- RCU, spinlocks, xarray, jiffies, bitmaps, and Ethernet helpers.
- KUnit visibility for `hsr_get_seq_block()` and PRP registration helper exports.

## Integration Points
- Forwarding calls node lookup, ingress registration, duplicate registration, supervision handling, and address substitutions.
- Debugfs and netlink node-status paths read node data through exported iteration/data helpers.
- Device finalization creates the self node and starts prune timers.

## Risks
- Supervision parsing mutates skb data pointers and must always push back the accumulated size before return.
- Duplicate bitmap reuse favors accepting uncertain frames; this matches the documented requirement but can allow occasional duplicates.
- Node merge locks two nodes by address order; changes must preserve lock ordering to avoid deadlock.
- Timer pruning removes nodes under RCU; readers must not dereference removed nodes outside RCU protection.

## Test/Build Signals
- `CONFIG_PRP_DUP_DISCARD_KUNIT_TEST` tests duplicate-discard behavior through KUnit-visible helpers.
- Runtime netlink notifications indicate ring errors and node-down events.
