# Research: sources/linux/net/mac80211/mesh_hwmp.c

## Purpose

`mesh_hwmp.c` implements Hybrid Wireless Mesh Protocol path selection for mac80211 mesh interfaces. It builds and parses HWMP management action frames, updates route metrics and mesh path state, resolves next hops for outgoing frames, queues and retries PREQs, reacts to PERR link/path failures, and sends proactive root announcements.

## Important APIs and Data Structures

- HWMP IE accessor macros decode PREQ, PREP, PERR, and RANN fields, including optional address-extension offsets for PREQ/PREP.
- `enum mpath_frame_type` selects PREQ, PREP, PERR, or RANN frame construction/processing.
- `mesh_path_sel_frame_tx()` constructs PREQ/PREP/RANN mesh action frames.
- `mesh_path_error_tx()` constructs deferred PERR frames and rate-limits them with `ifmsh->next_perr`.
- `ieee80211s_update_metric()` updates per-peer EWMA failure and rate metrics from TX status and can mark a peer link broken.
- `airtime_link_metric_get()` computes the HWMP airtime metric from expected throughput, EWMA tx rate, and EWMA failure average.
- `hwmp_route_info_get()` is the central route-learning function for PREQ/PREP frames.
- `mesh_rx_path_sel_frame()` parses incoming path-selection action frames and dispatches to PREQ, PREP, PERR, or RANN processors.
- `mesh_queue_preq()`, `mesh_path_start_discovery()`, and `mesh_path_timer()` implement PREQ queueing, discovery start, retry backoff, timeout, and gate fallback.
- `mesh_nexthop_lookup()`, `mesh_nexthop_resolve()`, and `mesh_path_refresh()` integrate HWMP with the data TX path.
- `mesh_path_tx_root_frame()` sends proactive RANN or PREQ root frames depending on configured root mode.

## Control Flow

Outgoing data first attempts `mesh_nexthop_lookup()`. In no-learn mode it may send directly to an established neighbor. Otherwise it looks up an active `mesh_path`, refreshes near-expiry paths, copies the next-hop address into the 802.11 header, sets MPS flags, and may seed the mesh fast-xmit cache. If lookup fails, `mesh_nexthop_resolve()` creates or finds an `mpath`, queues a PREQ if HWMP is enabled, caps the unresolved frame queue to `MESH_FRAME_QUEUE_LEN`, and returns `-ENOENT` after storing the skb.

PREQ discovery is decoupled through `mesh_queue_preq()`, which inserts a bounded `mesh_preq_queue` node and schedules mesh work or the path timer according to the minimum PREQ interval. `mesh_path_start_discovery()` dequeues one request, marks the path resolving for a fresh start, updates the local HWMP sequence number, transmits a PREQ, and arms `mpath->timer`. `mesh_path_timer()` stops when the path is resolved, doubles the discovery timeout and requeues on retry, or expires the path and either forwards pending frames through known gates or flushes them.

Incoming path-selection action frames enter `mesh_rx_path_sel_frame()`. It requires an established peer, parses IEs, validates supported IE lengths, and dispatches each IE. PREQ/PREP first pass through `hwmp_route_info_get()`, which learns routes to the originator/target and transmitter by comparing sequence numbers, metrics, fixed-path flags, and next-hop changes. PREQ handling may reply locally, reply from an active route when permitted, record gates, and forward with decremented TTL. PREP handling forwards unicast replies along an existing reverse path. PERR handling deactivates affected non-fixed paths when the PERR comes from the current next hop and forwards the error if forwarding is enabled. RANN handling records roots/gates, queues root-confirming PREQs when needed, and forwards RANNs while TTL permits.

## Dependencies

This file depends on `mesh.h`, `wme.h`, kernel allocation/ethernet/unaligned helpers, mac80211 TX status and station internals, skb management, timers, workqueue scheduling through `wiphy_work_queue()`, and cfg80211 bitrate calculation. It relies on path table functions implemented in `mesh_pathtbl.c`, peer-link failure handling in `mesh_plink.c`, and MPS frame flagging in `mesh_ps.c`.

## Integration Points

- TX path integration is through `mesh_nexthop_lookup()` and `mesh_nexthop_resolve()`, which mutate 802.11 frame addresses and may enqueue frames awaiting discovery.
- RX management integration is through `mesh_rx_path_sel_frame()`, called for mesh action path-selection frames.
- Path table integration includes `mesh_path_lookup()`, `mesh_path_add()`, `mesh_path_assign_nexthop()`, `mesh_path_tx_pending()`, gate APIs, fast-tx cache flushing, and pending-frame discard/flush.
- Peer-link integration includes established-peer checks before processing HWMP frames and `mesh_plink_broken()` when EWMA failures exceed `LINK_FAIL_THRESH`.
- Root-mode integration uses mesh configuration fields such as root mode, RANN interval, active path timeout, TTL, gate announcement protocol, PREQ intervals, and retry limits.

## Risks

- HWMP IE parsing is macro-based and length-sensitive. The dispatcher rejects unsupported lengths, but any new IE variant must update offsets carefully, especially AE handling.
- Sequence-number comparisons use wrap-aware macros plus a sanity delta for inactive paths; incorrect use can accept stale routes or reject valid post-reboot routes.
- `hwmp_route_info_get()` is the only non-manual route update point, so lock ordering around RCU, `mpath->state_lock`, and fast-tx flushing is critical.
- PREQ queue length is capped at 64 and per-path unresolved skb queues are capped at 10; congestion or route churn can drop traffic.
- `mesh_path_error_tx()` defers PERR TX to avoid driver-lock deadlocks, so callers must not expect immediate transmission.
- Airtime metric fallback depends on EWMA rate/failure state; missing or zero rate data produces `MAX_METRIC` and can suppress route use.

## Test and Build Signals

Build coverage should include mac80211 mesh enabled and warnings from unaligned IE access, timer APIs, and fallthrough paths. Runtime signals include successful PREQ/PREP route discovery, PERR invalidation, RANN root/gate discovery, TTL drop counters, retry/backoff behavior, path refresh near expiry, gate fallback for unresolved paths, and no-learn direct neighbor forwarding. Instrumented tests should monitor `mshstats`, pending queue lengths, path flags, sequence numbers, fast-tx cache flushes, lockdep, RCU diagnostics, and TX status-driven `mesh_plink_broken()` behavior.
