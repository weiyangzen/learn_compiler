# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/wmm.c

## Purpose

This file implements WMM transmit scheduling for the mwifiex driver. It maps IP/802.11 priorities to WMM access categories and TIDs, maintains per-TID receiver-address queues, handles admission-control downgrades, drives queue cleanup, and selects packets for transmission or 11n aggregation.

It is the main data-path arbitration layer between mwifiex packet enqueue, TDLS/connection state, 11n BA/AMSDU aggregation, and firmware handoff.

## Important APIs and Data Structures

- `tos_to_tid`, `tos_to_tid_inv`, `ac_to_tid`, and `wmm_aci_to_qidx_map` encode priority, TID, and access-category ordering.
- `disable_tx_amsdu` is a module parameter that disables TX AMSDU setup during WMM initialization.
- `mwifiex_ralist_add()` allocates one `struct mwifiex_ra_list_tbl` per TID for a receiver address.
- `mwifiex_wmm_setup_queue_priorities()` reads a WMM parameter IE and sorts ACs by average backoff to derive driver priority order.
- `mwifiex_wmm_setup_ac_downgrade()` and `mwifiex_wmm_downgrade_tid()` implement ACM-disabled AC fallback.
- `mwifiex_wmm_add_buf_txqueue()` queues normal data into a TID/RA list, including TDLS and management-frame special cases.
- `mwifiex_wmm_process_tx()` dequeues and transmits until queues are empty or the bus-specific TX path is saturated.
- `mwifiex_process_bypass_tx()` handles the special bypass queue that can send while the regular port is closed.
- `mwifiex_clean_txrx()` drains WMM, TDLS, bypass, reorder, BA, MPA, PCIe ring, and ack-status resources.

## Control Flow

Initialization enters through `mwifiex_wmm_init()`, which configures aggregation priorities, resets BA/reorder state, and initializes WMM counters for every private interface.

Association and firmware status updates feed WMM configuration:

1. `mwifiex_wmm_process_association_req()` appends a WMM information TLV when the BSS and HT configuration require it.
2. `mwifiex_ret_wmm_get_status()` parses firmware TLVs for per-AC status and WMM parameters.
3. Parsed values update queue priorities and AC downgrade maps.

TX enqueue starts at `mwifiex_wmm_add_buf_txqueue()`. The function rejects disconnected non-management traffic, derives the destination RA, handles TDLS link/setup states, downgrades the TID when needed, finds or creates the RA list, appends the SKB, and updates per-RA and per-WMM counters.

TX dequeue starts at `mwifiex_wmm_process_tx()`. It repeatedly calls `mwifiex_dequeue_tx_packet()`, which finds the highest-priority non-paused RA list across BSS priorities and TIDs. Depending on packet state and 11n/BA/AMSDU conditions, it sends a previously processed packet, a single packet, or an aggregate, and may initiate ADD BA or DEL BA negotiation.

Cleanup paths drain queued SKBs with failure completion callbacks before freeing RA nodes, preventing silent packet loss from the network stack perspective.

## Dependencies

This file depends on mwifiex internal headers `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, and `11n.h`. It uses Linux networking primitives such as `struct sk_buff`, SKB queues, `list_head`, spinlocks, atomics, `idr`, Ethernet helpers, and cfg80211/mac80211 interface mode constants.

Important internal dependencies include `mwifiex_process_tx()`, `mwifiex_write_data_complete()`, TDLS link helpers, `mwifiex_11n_aggregate_pkt()`, BA table helpers, `mwifiex_set_ba_params()`, `mwifiex_reset_11n_rx_seq_num()`, and bus callbacks in `adapter->if_ops`.

## Integration Points

- Firmware command handling calls `mwifiex_ret_wmm_get_status()` and association command assembly calls `mwifiex_wmm_process_association_req()`.
- Main TX submission calls `mwifiex_wmm_add_buf_txqueue()` and later `mwifiex_wmm_process_tx()`.
- 11n code is invoked for BA setup, BA teardown, AMSDU aggregation, and reorder cleanup.
- TDLS state controls whether packets use peer RA lists, wait in `tdls_txq`, or follow normal infrastructure RA routing.
- Bus backends influence readiness, queue drain limits, USB port selection, PCIe ring cleanup, and SDIO queue throttling.

## Risks

- Queue counters must stay consistent with SKB queue contents across paused RA lists, TDLS queues, requeue-on-EBUSY paths, and peer deletion.
- Several helpers intentionally release `ra_list_spinlock`; callers rely on those lock-transfer semantics.
- `mwifiex_wmm_get_highest_priolist_ptr()` returns an RA pointer after list traversal; later validity checks are necessary because cleanup can remove RA nodes.
- TDLS, management-frame, multicast, and non-RA-based queueing rules share one enqueue path and are easy to regress with small routing changes.
- Aggregation decisions couple packet counts, BA state, AMSDU permission, WPS state, firmware buffer size, and 11n capability.

## Test/Build Signals

Build coverage comes from the mwifiex driver configuration that compiles WMM and 11n support together. Useful runtime signals include WMM debug logs for AC priority sorting, RA list allocation, packet delay, queue dequeue, `-EBUSY` requeue events, BA setup, and host-to-card failures.

Focused validation should exercise association with WMM IE parsing, disconnected packet drops, TDLS setup and established paths, peer removal, TX pause/unpause accounting, bypass TX, AMSDU/AMPDU setup, and bus-specific throttling for USB, SDIO, and PCIe.
