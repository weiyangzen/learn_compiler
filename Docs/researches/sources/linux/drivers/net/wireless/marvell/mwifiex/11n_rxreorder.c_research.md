# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/11n_rxreorder.c

## Purpose

This file implements mwifiex 802.11n RX BlockAck reordering. It creates and deletes RX reorder tables, accepts ADDBA/DELBA command data, buffers out-of-order packets by sequence number, dispatches in-order packets to network receive paths, flushes holes by timer, handles BA timeout and RXBA sync events, and adjusts AMPDU RX window sizes for coexistence.

## Important APIs/Data Structures

- `mwifiex_11n_rx_reorder_pkt()` is the main RX sequencing entry point.
- `mwifiex_11n_create_rx_reorder_tbl()` allocates `mwifiex_rx_reorder_tbl` entries with sequence window state and flush timer.
- `mwifiex_del_rx_reorder_entry()` drains buffered packets, deletes timers, unlinks the table, and frees memory.
- Command builders include `mwifiex_cmd_11n_addba_req()`, `mwifiex_cmd_11n_addba_rsp_gen()`, and `mwifiex_cmd_11n_delba()`.
- Event/response handlers include `mwifiex_ret_11n_addba_resp()`, `mwifiex_11n_ba_stream_timeout()`, and `mwifiex_11n_rxba_sync_event()`.
- Dispatch helpers route AMSDU packets, UAP packets, and STA packets to the proper upper-layer receive functions.

## Control Flow

- ADDBA response generation accepts the peer request, applies local RX window and AMSDU policy, writes the response command, and creates a reorder table starting at the requested SSN.
- Incoming packets look up the TA/TID reorder table. Without a table they dispatch immediately; with a table, stale packets are dropped, BAR packets advance the window, out-of-window packets force dispatch up to a new start, and payloads are stored by sequence index.
- After inserting a packet, `mwifiex_11n_scan_and_dispatch()` emits contiguous buffered packets from the start window and rotates the linear buffer to emulate a circular window.
- Flush timers dispatch buffered packets up to the last occupied slot when holes persist.
- DELBA cleanup decides whether to remove RX reorder state or TX BA state based on event type and initiator bit.
- RXBA sync events parse TLVs and drop packets indicated by firmware bitmap by calling the reorder function with null payloads.

## Dependencies

- mwifiex core, firmware, util, WMM, 11n, and reorder headers.
- Kernel timers, workqueues, spinlocks, sk_buff queues, and endian helpers.
- cfg80211/mac80211 A-MSDU conversion helper `ieee80211_amsdu_to_8023s()`.
- Receive integration functions such as `mwifiex_recv_packet()`, `mwifiex_process_rx_packet()`, `mwifiex_uap_recv_packet()`, and TDLS action processing.

## Integration Points

- RX data processing calls `mwifiex_11n_rx_reorder_pkt()` when firmware metadata indicates sequence/TID information requiring reorder.
- Firmware command/event dispatch routes ADDBA, DELBA, BA timeout, and RXBA sync handling here.
- TX BA table cleanup crosses into `11n.c` through `mwifiex_get_ba_tbl()` and `mwifiex_11n_delete_tx_ba_stream_tbl_entry()`.
- Coexistence logic updates all private interfaces and triggers DELBA to renegotiate window sizes when active BSS count changes.

## Risks

- Reorder table pointers are returned after locks are dropped; deletion paths use additional RX processing locks and workqueue flushing to avoid use-after-free.
- Sequence arithmetic wraps at `MAX_TID_VALUE`; off-by-one errors can drop valid packets or dispatch stale data.
- Timer flush dispatches packets out of strict order when holes persist, a necessary recovery behavior but visible to higher layers.
- `mwifiex_11n_rxba_sync_event()` validates TLV sizes with `size_add()`, but exits on the first missing reorder table, potentially ignoring later TLVs.
- Null payloads are used to represent firmware-directed drops; dispatch helpers must preserve that convention.

## Test/Build Signals

- Build signal: `11n_rxreorder.o` is included in `mwifiex-y` and depends on 11n/aggregation constants.
- Runtime signal: ADDBA should create reorder tables, in-order traffic should dispatch immediately after scan, and delayed holes should flush after timer expiry.
- Event signal: DELBA and BA timeout should remove state and send firmware DELBA commands as appropriate.
- Robustness signal: RXBA sync with malformed TLV sizes should log warnings and stop parsing without overrunning the event buffer.
