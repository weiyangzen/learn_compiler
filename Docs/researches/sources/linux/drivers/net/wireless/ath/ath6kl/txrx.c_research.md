# Research: sources/linux/drivers/net/wireless/ath/ath6kl/txrx.c

## Purpose
`txrx.c` implements ath6kl transmit, receive, AP power-save queueing, HTC completion handling, RX buffer refill, A-MSDU buffer management, and receive aggregation/reordering. It is the main data-path bridge between netdev skbs, WMI data headers, HTC endpoints, and the Linux network stack.

## Important APIs/Data Structures
- TX APIs: `ath6kl_control_tx()`, `ath6kl_data_tx()`, `ath6kl_tx_queue_full()`, `ath6kl_tx_complete()`, and `ath6kl_tx_data_cleanup()`.
- RX APIs: `ath6kl_rx_refill()`, `ath6kl_alloc_amsdu_rxbuf()`, `ath6kl_refill_amsdu_rxbufs()`, `ath6kl_rx()`, and `ath6kl_cleanup_amsdu_rxbufs()`.
- Aggregation APIs: `aggr_init()`, `aggr_conn_init()`, `aggr_recv_addba_req_evt()`, `aggr_recv_delba_req_evt()`, `aggr_reset_state()`, and `aggr_module_destroy()`.
- AP power-save helpers queue unicast, multicast, U-APSD, and management delivery state through station queues and WMI PVB/APSD commands.
- `ath6kl_cookie` objects carry skb/map context through asynchronous HTC transmit completion.
- `struct aggr_info`, `struct aggr_info_conn`, `struct rxtid`, and hold queues maintain per-TID reorder state.

## Control Flow
Control TX traces WMI commands, validates endpoint/state, allocates a cookie, updates pending counters, wraps the skb in an HTC packet, and submits asynchronously. Data TX validates connection and WMI readiness, applies AP power-save queueing, prepares checksum metadata, converts Ethernet framing to WMI dot3, adds WMI data headers, maps traffic class or IBSS peer to an HTC endpoint, allocates a cookie, handles cloned alignment cases, and submits to HTC.

TX completion reaps HTC packets, recovers cookies/skbs, updates pending counters and netdev stats, clears control endpoint full state, frees cookies, purges completed skbs, and wakes stopped netdev queues. RX refill allocates HTC receive buffers; oversized pending frames can draw from the A-MSDU queue. `ath6kl_rx()` handles control endpoint WMI events separately, validates data lengths, tracks AP power-save state and trigger frames, strips WMI/meta/padding headers, converts frame format, optionally loops AP intra-BSS traffic back through TX, feeds unicast frames into aggregation reorder logic, and finally delivers skbs with `netif_rx()`.

Aggregation handles ADDBA/DELBA events by creating/deleting per-TID reorder windows. Incoming frames are queued by sequence number, in-order frames are delivered immediately, holes are released by timeout or window movement, and A-MSDU frames are sliced into individual Ethernet frames before delivery.

## Dependencies
This file depends on ath6kl core station/VIF state, WMI frame conversion and metadata helpers, HTC tx/rx APIs, debug and trace helpers, Linux netdev/skbuff queueing, timers, spinlocks, checksum metadata, and AP/IBSS constants from shared headers. It calls station lookup and cookie APIs from `main.c` and buffer allocation from `init.c`.

## Integration Points
- `init.c` registers these callbacks with HTC service endpoints.
- `main.c` calls TX cleanup on disconnect and uses aggregation initialization/reset for stations and VIFs.
- `recovery.c` is notified when the control endpoint fills.
- HIF transports complete lower-level sends/receives into HTC, which invokes this file’s callbacks.
- cfg80211-visible connection state controls whether TX/RX packets are accepted or dropped.

## Risks
This file has many asynchronous ownership transfers: cookies, skbs, HTC packets, AP PS queues, and aggregation hold queues must be freed exactly once. Error paths after cookie allocation can leak pending counters if not routed through HTC completion. AP power-save state depends on station flags and WMI bitmap updates staying synchronized. Reorder logic is sequence-number and timer sensitive; wrong window movement drops or reorders traffic. Intra-BSS forwarding can re-enter TX from RX. Checksum metadata and header conversions depend on accurate headroom and skb layout.

## Test/Build Signals
Build signals include successful linkage of HTC callbacks, WMI helper calls, and netdev TX entry points. Runtime signals include increasing tx/rx packet and byte stats, WMI command trace events, queue stop/wake behavior under endpoint pressure, AP PS delivery on PS-Poll/DTIM/U-APSD trigger, correct A-MSDU slicing, ADDBA/DELBA aggregation operation, and RX checksum completion when metadata is present. Failure signals include tx completion warnings, dropped frames from invalid WMI lengths, endpoint-full recovery, aggregation timeout spikes, skb allocation failures, and netdev queues stuck stopped.
