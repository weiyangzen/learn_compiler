# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00queue.c

## Purpose
`rt2x00queue.c` implements the common queue engine for rt2x00 drivers. It allocates queue entries and RX skbs, maps/unmaps DMA buffers, builds TX descriptors from mac80211 metadata, handles beacon updates, advances ring indexes, controls queue start/stop/pause/flush behavior, and allocates the per-device queue array.

## Important APIs/Data Structures
- Buffer helpers: `rt2x00queue_alloc_rxskb()`, `rt2x00queue_map_txskb()`, `rt2x00queue_unmap_skb()`, `rt2x00queue_free_skb()`, frame alignment, and L2 padding helpers.
- TX path: `rt2x00queue_write_tx_frame()` builds `struct txentry_desc`, claims a `struct queue_entry`, invokes chip callbacks, writes descriptors, and kicks queues.
- Beacon path: `rt2x00queue_update_beacon()` and `rt2x00queue_clear_beacon()` own per-interface beacon skbs and chip callbacks.
- Ring/index helpers: `rt2x00queue_for_each_entry()`, `rt2x00queue_get_entry()`, and `rt2x00queue_index_inc()`.
- Queue state helpers: pause/unpause/start/stop/flush for individual queues and all queues.
- Allocation lifecycle: `rt2x00queue_allocate()`, `rt2x00queue_initialize()`, `rt2x00queue_uninitialize()`, and `rt2x00queue_free()`.

## Control Flow
TX descriptor creation starts from mac80211 `ieee80211_tx_info`, determines ACK, RTS/CTS, fragmentation, timestamp, retry, rate mode, crypto, sequence number, and either PLCP or HT fields. `rt2x00queue_write_tx_frame()` then preserves rate-report metadata in `skb_frame_desc`, strips or copies IV data when required, applies L2 padding or DMA alignment, locks the queue, claims the current entry, maps/skb-writes data through chip callbacks, records BARs for BlockAck tracking, marks data pending, advances `Q_INDEX`, writes the hardware descriptor, and kicks the queue unless bursting. Completion paths advance `Q_INDEX_DONE` elsewhere through rt2x00lib. Allocation first creates queue entry arrays, then RX skbs, and teardown frees RX skbs and entries.

## Dependencies
The file depends on `rt2x00.h` and `rt2x00lib.h` for device capabilities, crypto helpers, debug dumps, BAR tracking, and chip callbacks. It uses Linux DMA mapping, sk_buff manipulation, mac80211 TX metadata, queue lock primitives, and helper macros/data structures declared in `rt2x00queue.h`.

## Integration Points
`rt2x00mac.c` submits frames and beacons into this layer. MMIO and USB transports provide different `priv_size`, descriptor, DMA, URB, kick, and flush behavior through `struct rt2x00_ops` and `struct rt2x00lib_ops`. Chip drivers implement `queue_init`, `write_tx_desc`, `write_beacon`, `clear_entry`, `start_queue`, `stop_queue`, and `kick_queue`.

## Risks
Queue indexes are concurrency-sensitive and split across `Q_INDEX`, `Q_INDEX_DMA_DONE`, and `Q_INDEX_DONE`; incorrect advancement can corrupt rings or leak skbs. TX entry ownership must match chip descriptor ownership, and the code logs severe errors when a supposedly free entry is still owned by hardware. L2 padding, IV stripping, and DMA alignment modify skb layout before descriptors are written, so capability flags must match hardware needs. Beacon update frees or replaces skbs under interface locks; failures can leave beacon state stale.

## Test/Build Signals
Build signals include exported queue symbols resolving for MMIO/USB/chip modules and all optional crypto code compiling. Runtime signals include stable TX under full queues, mac80211 queue pause/wake behavior at thresholds, successful RX skb allocation and DMA mapping, beacon update/clear in AP mode, no "Corrupt queue" or "Arrived at non-free entry" reports, and flushes leaving queues empty.
