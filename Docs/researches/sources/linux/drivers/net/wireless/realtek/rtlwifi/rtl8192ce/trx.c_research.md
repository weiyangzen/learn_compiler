# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/trx.c

## Purpose
This file implements the PCIe RTL8192CE transmit and receive descriptor handling. It maps mac80211 frames into Realtek firmware queues, decodes RX descriptors into `rtl_stats` and `ieee80211_rx_status`, fills TX descriptors with DMA addresses and rate/security metadata, and provides descriptor accessor hooks used by the PCI ring code.

## Important APIs/Data Structures
The exported entry points are `rtl92ce_rx_query_desc`, `rtl92ce_tx_fill_desc`, `rtl92ce_tx_fill_cmddesc`, `rtl92ce_set_desc`, `rtl92ce_get_desc`, `rtl92ce_is_tx_desc_closed`, and `rtl92ce_tx_polling`. Important local helpers include `_rtl92ce_map_hwqueue_to_fwqueue`, `_rtl92ce_query_rxphystatus`, and `_rtl92ce_translate_rx_signal_stuff`. The implementation consumes `struct rx_desc_92c`, `struct tx_desc_92c`, `struct rx_fwinfo_92c`, `struct rtl_tcb_desc`, and PCI TX rings.

## Control Flow
RX flow starts with descriptor bit extraction, then fills stats/status fields, applies CRC/decrypt/rate/bandwidth flags, optionally parses PHY status, and returns the packet status to the common RX path. TX flow maps the skb for PCI DMA, computes first/last fragment state, obtains rate-control metadata with `rtl_get_tcb_desc`, fills descriptor fields, assigns queue/rate/security/AMPDU/RTS state, and leaves ownership for hardware. Descriptor set/get helpers are thin switch dispatchers over descriptor field names.

## Dependencies
The file depends on rtlwifi core headers for `rtl_priv`, PCI rings, stats helpers, skb/frame helpers, and mac80211 state. It also depends on RTL8192CE register, PHY, LED, and descriptor definitions from `reg.h`, `def.h`, `phy.h`, and `trx.h`.

## Integration Points
The PCI HAL operation table can call these functions for TX descriptor preparation, RX descriptor query, polling, and ring ownership checks. The RX PHY path feeds rtlwifi signal processing, while TX descriptor fields integrate with firmware queue selection, hardware encryption, AMPDU aggregation, power-save null frames, and PCI DMA ownership.

## Risks
Descriptor bit positions and DMA addresses are hardware ABI and must match `trx.h`. A failed DMA mapping returns without filling the descriptor, so callers must handle dropped TX. Robust management frames need special decrypted-flag handling. `rtl92ce_is_tx_desc_closed` checks the ring current index rather than the passed index, so callers must align ring cursor expectations carefully.

## Test/Build Signals
Build coverage requires RTL8192CE PCI support. Runtime signals include successful association, encrypted traffic, AMPDU traffic, beacon and management TX, RX RSSI reporting, no DMA mapping warnings, and correct TX polling per queue.
