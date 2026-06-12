# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/11n_aggr.c

## Purpose

This file builds outbound 802.11n A-MSDU aggregate packets for mwifiex. It converts queued Ethernet frames into AMSDU subframes, prepends a firmware TxPD, handles interface header reservation, submits the aggregate to the bus, and requeues on transient bus backpressure.

## Important APIs/Data Structures

- `mwifiex_11n_aggregate_pkt()` is the exported aggregation entry point and consumes packets from a WMM RA list.
- `mwifiex_11n_form_amsdu_pkt()` creates a single AMSDU subframe with DA, SA, length, RFC1042 SNAP header, payload, and 4-byte alignment padding.
- `mwifiex_11n_form_amsdu_txpd()` prepends and fills the firmware `struct txpd` for an aggregate.
- `struct tx_packet_hdr`, `struct rfc_1042_hdr`, `struct mwifiex_txinfo`, `struct mwifiex_tx_param`, and WMM RA-list sk_buff queues are central to the path.

## Control Flow

- Aggregation starts with `ra_list_spinlock` held and peeks the first skb to inherit metadata.
- A DMA-aligned aggregate skb is allocated at adapter TX buffer size, then bus-interface header and TxPD headroom are reserved.
- The function repeatedly dequeues RA-list packets while the aggregate fits, temporarily drops the RA-list lock to form subframes and complete original skbs, then reacquires and validates the RA list.
- After the loop, final padding is trimmed, TxPD and interface header are pushed, and `aggr_num` metadata is set.
- If data is already in flight or power-save TX lock is active, the aggregate is queued to `adapter->tx_data_q`; otherwise it is submitted through USB or generic `host_to_card`.
- `-EBUSY` requeues the aggregate on the RA list and marks it as requeued; hard failure completes the aggregate with an error.

## Dependencies

- mwifiex core, firmware, util, WMM, 11n, and aggregation headers.
- Linux sk_buff allocation/manipulation and Ethernet/SNAP header definitions.
- Adapter bus operations for USB and non-USB host-to-card submission.
- Power-save/UAPSD helpers such as `mwifiex_check_last_packet_indication()`.

## Integration Points

- WMM scheduling calls `mwifiex_11n_aggregate_pkt()` for RA/TID queues eligible for AMSDU aggregation.
- TX completion accounting uses `mwifiex_write_data_complete()` for original MSDUs and the aggregate skb.
- Bus interface implementations consume the aggregate skb and `tx_param.next_pkt_len`.
- Power-save logic uses TxPD flags and `adapter->tx_lock_flag` to mark last STA packets.

## Risks

- The function intentionally releases and reacquires `ra_list_spinlock`; stale RA-list pointers are mitigated by `mwifiex_is_ralist_valid()` but remain a critical concurrency boundary.
- Buffer sizing uses `adapter->tx_buf_size` and checks current aggregate length plus source length and SNAP overhead; padding tailroom is checked later.
- `aggr_num` is set to `aggr_num * 2`, reflecting driver accounting conventions that must match downstream completion logic.
- On `-EBUSY`, the aggregate skb is placed back on the original RA list, not split back into original MSDUs.

## Test/Build Signals

- Build signal: `11n_aggr.o` is part of `mwifiex-y` and requires WMM and firmware TxPD definitions.
- Runtime signal: aggregated TX should show fewer host-to-card submissions than queued MSDUs and correct completion accounting.
- Failure signal: host-to-card `-EBUSY` should requeue without losing packets; hard failures should increment `num_tx_host_to_card_failure`.
- Packet-format signal: receivers should accept AMSDU subframe length/SNAP formatting and alignment.
