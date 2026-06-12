# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_ring.c

## Purpose
`aq_ring.c` implements software ring allocation, DMA descriptor backing memory, RX page recycling, TX completion cleanup, RX packet construction, XDP receive/transmit handling, queue stop/wake logic, PTP timestamp extraction hooks, and per-ring statistics for Atlantic TX/RX rings.

## Important APIs/Data Structures
- `aq_ring_tx_alloc()`, `aq_ring_rx_alloc()`, and `aq_ring_hwts_rx_alloc()` allocate normal and PTP hardware-timestamp rings.
- `aq_ring_init()`, `aq_ring_rx_deinit()`, `aq_ring_free()`, and `aq_ring_hwts_rx_free()` manage ring state and DMA memory lifetime.
- `aq_ring_tx_clean()` unmaps TX DMA buffers, updates TX stats, frees SKBs or returns XDP frames.
- `aq_ring_rx_clean()` dispatches to classic SKB RX or XDP RX based on `aq_xdp_locking_key`.
- `aq_ring_rx_fill()` obtains/reuses pages and posts RX buffers.
- `aq_xdp_xmit()` sends externally supplied XDP frames through TX rings.
- `aq_ring_fill_stats_data()` exports RX/TX software stats in ethtool queue-stat order.

## Control Flow
TX rings allocate a `buff_ring` array plus coherent descriptor memory. RX rings additionally derive page order, headroom, and tailroom from whether XDP is active. TX completion cleanup walks from `sw_head` to `hw_head`, unmaps each DMA segment, waits for whole packets when SOP/EOP spans descriptors, frees terminal SKBs or XDP frames, and advances `sw_head`.

RX fill checks free descriptor availability, gets reusable or newly allocated pages, records DMA addresses in `aq_ring_buff_s`, and advances `sw_tail`; hardware-specific code later writes descriptors and tail pointers. RX cleaning validates multi-descriptor packet completion, handles errors, syncs DMA for CPU, builds SKBs with header copy and page frags, applies VLAN/checksum/hash metadata, records RX queue, and submits to GRO. XDP cleaning prepares an `xdp_buff`, handles multi-buffer fragments, runs the BPF program, and implements PASS/TX/REDIRECT/DROP/ABORTED behavior.

## Dependencies
It depends on `aq_nic.h`, `aq_hw.h`, `aq_hw_utils.h`, `aq_ptp.h`, `aq_vec.h`, `aq_main.h`, Linux DMA/page/skb/netdevice APIs, XDP APIs, BPF trace helpers, VLAN, checksum, and GRO facilities. Hardware descriptor formatting and head/tail movement are delegated to `aq_hw_ops`.

## Integration Points
`aq_vec.c` invokes RX receive, RX clean, RX fill, TX head update, and TX clean from NAPI. `aq_nic.c` allocates and maps TX buffers into rings. `aq_ptp.c` allocates dedicated PTP rings and uses hardware timestamp cleanup. Hardware files consume the ring buffers to program descriptors and parse writebacks.

## Risks
- Page recycling depends on reference counts and page offsets; mistakes can produce DMA use-after-free or memory leaks.
- Multi-fragment RX completion uses `next` and ring-range checks; malformed hardware writebacks can stop cleaning or mark errors.
- XDP multi-buffer support depends on program capability flags and correct reference accounting.
- `aq_rx_checksum()` contains a duplicated checksum increment line in the listed snapshot; `__aq_ring_xdp_clean()` also shows an apparent duplicated `if (buff_->next >= rx_ring->size)` line, both build/logic risk signals.
- `aq_ring_hwts_rx_alloc()` allocates descriptor memory with an extra byte count; the matching free path must use the same size.

## Test/Build Signals
Build coverage should include XDP enabled, PTP enabled, and standard SKB-only builds. Runtime signals include high-throughput TX/RX without queue stalls, successful jumbo/LRO/multi-fragment RX, XDP PASS/TX/REDIRECT/DROP stats changes, correct VLAN/checksum/hash metadata, PTP RX timestamp extraction, no DMA mapping leaks on error paths, and stable ethtool queue stats.
