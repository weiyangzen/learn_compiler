# Research: sources/linux/drivers/net/wireless/ath/wil6210/rx_reorder.c

## Purpose

`rx_reorder.c` implements RX BlockAck reorder handling for aggregated 802.11 traffic and ADDBA negotiation helpers. It buffers out-of-order frames per station/TID, releases in-order frames to the network stack, handles BAR frames, and allocates/frees per-TID reorder state.

## Important APIs and Data Structures

- Sequence helpers `seq_less()`, `seq_inc()`, `seq_sub()`, and `reorder_index()` implement 12-bit sequence arithmetic.
- `wil_rx_reorder()` is the main RX data path for reorder decisions.
- `wil_rx_bar()` advances reorder state in response to BlockAck Request frames.
- `wil_tid_ampdu_rx_alloc()` and `wil_tid_ampdu_rx_free()` manage `struct wil_tid_ampdu_rx`.
- `wil_addba_rx_request()` handles incoming ADDBA RX requests and sends WMI responses.
- `wil_addba_tx_request()` starts TX-side ADDBA negotiation for a ring.
- Reorder state uses `head_seq_num`, `ssn`, `buf_size`, `stored_mpdu_num`, and an SKB reorder buffer.

## Control Flow

RX frames are classified by MID/CID/TID and multicast status. Frames without valid VIF/station/reorder state go directly to `wil_netif_rx_any()`, while multicast duplicates are dropped by sequence tracking. For active aggregation, old or duplicate frames are dropped, far-ahead frames slide the window and release buffered frames, in-order frames are delivered immediately, and out-of-order frames are stored until missing earlier frames arrive. BAR handling releases buffered frames up to the requested sequence. ADDBA RX requests validate CID/station state, choose an aggregation window, send firmware response, then install fresh reorder state if accepted.

## Dependencies

The file depends on netdevice/SKB delivery, wil6210 station/VIF structures, RX descriptor/status sequence helpers from TX/RX headers, WMI ADDBA commands, and kernel memory allocation.

## Integration Points

RX packet handling code calls `wil_rx_reorder()` before delivery. WMI event handling calls ADDBA request helpers and BAR handling when firmware reports aggregation events. `debugfs.c` prints per-TID reorder and crypto state. Connection teardown in `main.c` frees reorder state through station cleanup.

## Risks

Sequence-window arithmetic must handle 12-bit wrap correctly or frames can be reordered, leaked, or dropped incorrectly. Buffer replacement for duplicate indexes must free SKBs safely. ADDBA negotiation must not install reorder state for disconnected stations. Multicast duplicate tracking is separate from BlockAck reorder and can regress broadcast/multicast delivery if sequence handling changes.

## Test and Build Signals

Build signals include RX descriptor helper availability and WMI ADDBA declarations. Runtime tests should cover in-order, out-of-order, duplicate, old, window-jump, wraparound, BAR release, ADDBA accept/decline, and teardown with buffered SKBs.
