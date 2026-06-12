# Research: sources/linux/drivers/net/wireless/realtek/rtw88/tx.c

## Purpose
This file implements common rtw88 TX preparation and scheduling: TX descriptor filling, packet metadata derivation, TX status report tracking, reserved-page/H2C SKB construction, mac80211 TX entry points, software TXQ draining, aggregation prompting, and queue mapping.

## Important APIs/Data Structures
- `rtw_tx_fill_tx_desc()` encodes `struct rtw_tx_pkt_info` into the 10-word hardware descriptor.
- `rtw_tx_pkt_info_update()` derives MAC ID, rate/rate ID, aggregation, RTS, bandwidth, STBC/LDPC, security type, report sequence, packet size, descriptor offset, queue select, and statistics.
- `rtw_tx_report_enqueue()` and `rtw_tx_report_handle()` correlate firmware CCX TX reports with queued SKBs.
- `rtw_tx()`, `__rtw_tx_work()`, `rtw_tx_work()`, `rtw_txq_init()`, and `rtw_txq_cleanup()` implement direct and TXQ-based transmission.
- `rtw_tx_queue_mapping()` maps SKBs to rtw88 hardware queues.

## Control Flow
Direct TX builds a zeroed packet-info structure, updates it from mac80211 control/station/SKB state, submits it through `rtw_hci_tx_write()`, and kicks the HCI. TXQ work locks the TXQ list, asks mac80211 for queued frame depth, dequeues frames, checks whether BA aggregation should be requested, prepares packet info, writes through HCI, removes completed TXQs from the list, then kicks the HCI. TX report flow assigns sequence numbers for requested status, queues SKBs under a spinlock, purges stale reports on a timer, and completes matching SKBs when firmware reports arrive.

## Dependencies
The file depends on mac80211 TX structures, firmware C2H report formats, rtw88 HCI ops, power-save/debug helpers, station/vif private data, chip descriptor size and checksum op, and rate/cipher constants.

## Integration Points
USB and SDIO transports call `rtw_tx_fill_tx_desc()` and consume `rtw_tx_pkt_info`. Reserved page and H2C firmware command paths use the helper SKB builders. mac80211 interacts through the rtw88 ops that eventually call `rtw_tx()` and TXQ functions. Security CAM programming must align with descriptor `sec_type`.

## Risks
Descriptor fields are hardware-sensitive, especially queue select, offset, checksum, security type, and report sequence. TX status SKBs are held until firmware reports or purge timeout; missing reports cause warning and queue purge. Aggregation setup avoids VO, BA-blocked queues, PAE frames, and non-station queues, but incorrect flags can trigger unwanted BA sessions. Fixed-rate debug state overrides normal rate selection.

## Test/Build Signals
Signals include successful descriptor checksum validation by hardware, data/mgmt TX, requested TX status completion, BA session setup for eligible TIDs, reserved-page/H2C writes, queue mapping for beacon/mgmt/multicast/AC frames, and no repeated "failed to write TX skb to HCI" errors.
