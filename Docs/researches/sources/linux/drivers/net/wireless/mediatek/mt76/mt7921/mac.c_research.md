# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/mac.c

## Purpose
This file implements MT7921 common MAC data-path handling: WTBL maintenance, RX descriptor parsing, TX status/free event processing, station airtime/RSSI polling, reset recovery work, coredump collection, and shared USB/SDIO TX preparation/completion helpers.

## Important APIs/data structures
Public functions include `mt7921_mac_wtbl_update()`, `mt7921_mac_add_txs()`, `mt7921_rx_check()`, `mt7921_queue_rx_skb()`, `mt7921_mac_reset_work()`, `mt7921_coredump_work()`, `mt7921_usb_sdio_tx_prepare_skb()`, `mt7921_usb_sdio_tx_complete_skb()`, `mt7921_usb_sdio_tx_status_data()`, and IPv6 offload worker `mt7921_set_ipv6_ns_work()` when enabled. Key internal functions are `mt7921_mac_sta_poll()`, `mt7921_mac_fill_rx()`, `mt7921_mac_tx_free()`, and `mt7921_vif_connect_iter()`.

## Control flow
RX packets enter through `mt7921_queue_rx_skb()`. It classifies descriptor packet type, routes firmware events to MCU handling, TXS events to TX status parsing, TXRX notify packets to TX-free cleanup, and normal packets through `mt7921_mac_fill_rx()` before handing them to mt76 RX. `mt7921_rx_check()` provides an early packet-type filter for RX poll paths. TX-free events release DMA tokens, update retry/failure stats, free SKBs, poll station airtime, and reschedule TX work. Reset work stops queues and PM work, retries bus-specific reset, completes aborted scans, reconnects active interfaces through MCU BSS/STA commands, and reschedules power save.

## Dependencies
The file depends on connac2 RX/TX descriptor definitions, mt76 token and queue helpers, mac80211 RX status and station APIs, devcoredump, firmware event queues, mt7921 MCU helpers, and bus-type checks for MMIO/USB/SDIO behavior.

## Integration points
Bus-specific driver ops point `.rx_check` and `.rx_skb` here. PCIe uses `pci_mac.c` for TX prepare, while USB/SDIO use this file's shared TX helpers. MCU event handling in `mcu.c` feeds TX-done data into `mt7921_mac_add_txs()`. `main.c` station add/remove paths prepare WCIDs and WTBL entries that this file later polls and updates.

## Risks
RX descriptor parsing is offset-sensitive; invalid group bits, padding, or header translation state can corrupt skb interpretation. The code drops malformed or unsupported packets, so descriptor ABI changes require synchronized updates. Reset work must coordinate with PM, scan, ROC, and bus-hung states. Coredump aggregation has a fixed maximum size and discards overflow. USB/SDIO TX preparation must release packet IDs on padding errors to avoid leaks.

## Test/build signals
Runtime signals include successful data RX with checksum offload, monitor/radiotap correctness, TX status completion, airtime accounting, reset recovery, and coredump emission after firmware asserts. Build coverage comes from common MT7921 plus USB/SDIO exports. Tests should include encrypted RX, A-MSDU, header translation, TXS/free events, and firmware reset recovery.
