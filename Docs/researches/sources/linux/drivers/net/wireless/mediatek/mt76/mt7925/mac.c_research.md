# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/mac.c

## Purpose
This file implements MT7925 MAC packet processing and recovery glue. It translates RX descriptors into mac80211 status, writes TX descriptors, handles TX status/free events, polls per-station airtime/rate state, supports USB/SDIO TX preparation, collects firmware coredumps, and performs system-error reset work.

## Important APIs and Data Structures
- `mt7925_mac_wtbl_update()` updates WTBL entries and waits for hardware completion.
- `mt7925_mac_sta_poll()` drains `sta_poll_list`, reads WTBL airtime counters, updates mac80211 airtime, refreshes GI/rate flags, and records ACK signal EWMA.
- `mt7925_mac_fill_rx_rate()` and `mt7925_mac_fill_rx()` parse MT7925 RX vectors/descriptors into `struct mt76_rx_status`, including CCK/OFDM/HT/VHT/HE/EHT rates, bandwidth, decryption flags, checksum state, and header translation.
- `mt7925_mac_write_txwi()` builds MT7925 TXWI descriptors for 802.3, 802.11, beacons, firmware-discovery frames, management frames, fixed-rate frames, and status-requested frames.
- `mt7925_mac_add_txs()`, `mt7925_txwi_free()`, and `mt7925_mac_tx_free()` process TX status and TX-free notifications.
- `mt7925_rx_check()` and `mt7925_queue_rx_skb()` dispatch RX packets to MCU events, TX status/free handling, or normal mac80211 RX.
- `mt7925_mac_reset_work()` and `mt7925_coredump_work()` implement error recovery and coredump forwarding.
- `mt7925_usb_sdio_tx_prepare_skb()`, `mt7925_usb_sdio_tx_complete_skb()`, and `mt7925_usb_sdio_tx_status_data()` adapt TX for non-MMIO transports.

## Control Flow
RX starts by classifying `MT_RXD0_PKT_TYPE`. MCU events are passed to `mt7925_mcu_rx_event`, TX-free notifications release tokens and complete SKBs, TXS packets update status, and normal frames are parsed by `mt7925_mac_fill_rx()` before calling `mt76_rx`.

TX starts with `mt7925_mac_write_txwi()`, which chooses packet format and LMAC queue from frame type, transport, queue id, BSS state, and beacon/discovery changes. Completion paths unmap TXP buffers, update retry/failure counters from TX-free records, optionally start BA sessions, complete SKBs, and reschedule the TX worker.

Reset work stops queues and PM/mac work, repeatedly calls shared device reset under mutex, completes aborted scans, wakes queues, reconnects active interfaces through MCU dev/BSS/STA/beacon updates, reschedules power save, and resets regulatory state to world domain.

## Dependencies
The file depends on mt76 DMA/token/status infrastructure, mac80211 TX/RX status types, shared connac3 descriptor macros, MT7925 MCU helpers, regulatory helpers, devcoredump, and USB/SDIO header helpers.

## Integration Points
Bus drivers install this file's RX/TX callbacks through mt76 driver ops. `main.c` relies on the station add/remove/event functions exported from this file through mt76 ops. `mcu.c` sends TX done events back into `mt7925_mac_add_txs`, and `init.c` initializes reset/coredump/IPv6 work items implemented here.

## Risks
- Descriptor parsing is tightly coupled to hardware bit layouts; incorrect bit fields can corrupt RX status or drop valid frames.
- Header translation reversal for mesh and decrypted frames manipulates skb headroom and must preserve 802.11 semantics.
- TX status matching depends on packet IDs and WCID tables; leaks or stale WCIDs can misattribute completions.
- Reset recovery replays firmware state for live interfaces and can race with scan, PM, or station teardown if locking assumptions change.
- The source contains duplicated-looking lines in the inspected `mt7925_vif_connect_iter` area; any future edits should verify the exact compile state.

## Test and Build Signals
Build signals include exported symbols used by PCIe/USB modules. Runtime validation includes normal RX with accurate rate/band/decryption flags, successful TX completion and BA setup, working USB/SDIO TX preparation, coredump generation after firmware assert, recovery after `chip_reset`, and no stuck queues after TX-free processing.
