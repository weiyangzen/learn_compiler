# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_txrx.c

## Purpose
Shared TX/RX glue between mac80211/mt76 queues and mt76x02 MAC descriptors. It selects WCIDs, routes RX MCU events, computes per-rate TX power adjustment, prepares MMIO TX descriptors, and exposes status polling.

## Important APIs/Data Structures
Important APIs are `mt76x02_tx`, `mt76x02_queue_rx_skb`, `mt76x02_tx_get_max_txpwr_adj`, `mt76x02_tx_get_txpwr_adj`, `mt76x02_tx_set_txpwr_auto`, `mt76x02_tx_status_data`, and `mt76x02_tx_prepare_skb`.

## Control Flow
Transmit chooses station, VIF group, or global WCID and delegates to `mt76_tx`. RX sends MCU queue packets to `mt76_mcu_rx_event`, otherwise removes RXWI, lets the MAC parser fill status, and passes valid skbs to mt76 RX. TX preparation writes TXWI, assigns a packet ID or rate-encoded no-skb ID, selects EDCA/MGMT qsel, marks WIV when hardware keying is unavailable, and records EWMA packet length.

## Dependencies
Depends on mac80211 skb control blocks, mt76 TX/RX/status helpers, shared MAC descriptor writer/parser, DMA qsel fields, rate-power tables, and register helpers for automatic TX power adjustment.

## Integration Points
Used by PCI `drv_ops` and USB/PCI mac80211 TX operations, with USB having a separate wrapper for extra DMA headers. It connects mac80211 frame submission to hardware queue descriptors.

## Risks
WCID selection mistakes break unicast/group encryption and status reporting. TX power adjustment is bounded but depends on calibrated target/rate power. Packet ID fallback must preserve enough rate/AC info for no-skb status reports.

## Test/Build Signals
Build requires mt76 queue/status APIs and shared MAC/DMA headers. Runtime signals include successful data TX/RX, MCU event handling, tx status availability, and correct txpower/TPC behavior.
