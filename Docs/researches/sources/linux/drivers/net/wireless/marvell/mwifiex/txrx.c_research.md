# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/txrx.c

## Purpose
`txrx.c` is the generic TX/RX coordinator for mwifiex. It dispatches received packets to station or uAP handlers, sends prepared skbs through the active bus interface, manages a deferred TX queue when the bus is busy or locked, completes TX accounting, wakes stopped netdev queues, and handles firmware TX-status events.

## Important APIs/Data Structures
Important APIs are `mwifiex_handle_rx_packet`, `mwifiex_process_tx`, `mwifiex_process_tx_queue`, `mwifiex_write_data_complete`, and `mwifiex_parse_tx_status_event`. Important structures include `struct rxpd`, `struct txpd`, `struct mwifiex_rxinfo`, `struct mwifiex_txinfo`, `struct mwifiex_tx_param`, `struct mwifiex_adapter`, `struct mwifiex_private`, `struct tx_status_event`, `struct sk_buff`, and netdev TX queues.

## Control Flow
RX dispatch reads the BSS number/type from `rxpd`, resolves the matching private interface, initializes RX control-block metadata, then calls uAP or station RX processing based on BSS role. TX processing validates skb length/headroom, builds the role-specific TxPD, queues the skb if `data_sent` or `tx_lock_flag` blocks immediate transfer, otherwise calls `if_ops.host_to_card` using `priv->usb_port` for USB or `MWIFIEX_TYPE_DATA` for other buses. Deferred queue processing pops skbs, updates queued counters, computes `next_pkt_len`, and retries host-to-card. Completion updates statistics, bridged packet counts, pending counters, and wakes WMM netdev queues below low-water marks. TX status events remove ack-tracked frames and report EAPOL or management TX status to cfg80211.

## Dependencies
The file includes `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, and `wmm.h`. It depends on station/uAP TxPD builders, station/uAP RX processors, adapter bus operations, WMM priority mapping, ack status IDR state, and cfg80211 management TX status.

## Integration Points
Bus drivers call `mwifiex_handle_rx_packet` for data frames and complete sends through `mwifiex_write_data_complete`. WMM queueing and main work scheduling feed `mwifiex_process_tx_queue`. uAP bridging relies on the bridged-packet completion path to decrement `pending_bridged_pkts`.

## Risks
Return-code semantics from `host_to_card` must stay aligned with skb ownership rules. `-EBUSY` reinserts packets and adjusts aggregate counters, while `0` and error paths complete/free skbs immediately. TX queue wake logic assumes `wmm_tx_pending` remains balanced across all enqueue and completion paths.

## Test/Build Signals
Useful signals are data TX/RX on station and uAP roles, bus busy retries, USB versus non-USB send paths, aggregate skb completion, bridged uAP traffic, TX timeout recovery, queue stop/wake behavior, and cfg80211 TX status callbacks for EAPOL/action frames.
