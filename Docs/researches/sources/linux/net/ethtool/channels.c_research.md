# Research: sources/linux/net/ethtool/channels.c

## Purpose
This file implements ethtool netlink get/set support for network device channel counts: RX, TX, other, and combined queues.

## Important APIs and Data Structures
The local request/reply structures are `channels_req_info` and `channels_reply_data`, carrying `struct ethtool_channels`. Public objects are `ethnl_channels_get_policy`, `ethnl_channels_set_policy`, and `ethnl_channels_request_ops`. It depends on driver `ethtool_ops->get_channels` and `set_channels`.

## Control Flow
GET validates the header, calls `get_channels` under `ethnl_ops_begin()`/complete, computes fixed reply size, and emits only channel classes with nonzero maximums. SET validates that both get and set ops exist, reads current channels, applies supplied netlink attributes, and returns immediately on no-op. It then validates requested counts against driver maximums, ensures at least one RX and one TX path remain, calls `ethtool_check_max_channel()` to protect RSS/rxnfc/memory-provider references, checks queues being removed are not busy, and finally invokes `set_channels`.

## Dependencies
The file depends on `net/netdev_queues.h`, ethtool netlink helpers, netdev queue busy checks, and shared `ethtool_check_max_channel()` from `common.c`. It expects surrounding generic netlink dispatch to handle request parsing, locking, and notifications according to `ethnl_request_ops`.

## Integration Points
The handler integrates channel changes with RSS indirection and ntuple filter safety through `common.c`. It also integrates with queue lifetime rules via `netdev_queue_busy()`. Notifications use `ETHTOOL_MSG_CHANNELS_NTF`.

## Risks
Reducing channels can invalidate RSS tables, flow classifier rules, or memory-provider queue bindings; the explicit checks prevent that. Drivers may report zero maxima for unsupported channel classes, so reply emission is conditional. The busy-queue loops compare old and new RX/TX queue ranges and must match queue indexing semantics.

## Test and Build Signals
Build coverage comes through `ethtool_nl.o`. Runtime signals include netlink `CHANNELS_GET` output matching driver values, `CHANNELS_SET` rejecting counts beyond maxima or below active references, and notifications after successful changes.
