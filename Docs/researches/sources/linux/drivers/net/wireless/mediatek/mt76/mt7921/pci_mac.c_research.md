# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/pci_mac.c

## Purpose
This file provides PCIe-specific MT7921 MAC data-path helpers: TX descriptor preparation for DMA/tokenized PCIe queues and full MAC reset recovery for PCIe devices.

## Important APIs/data structures
`mt7921e_tx_prepare_skb()` is installed as the PCIe `.tx_prepare_skb` driver op. `mt7921e_mac_reset()` is the PCIe HIF reset hook. It uses mt76 token caches, `struct mt76_connac_hw_txp`, `struct mt76_txwi_cache`, PCIe interrupt registers, WPDMA reset helpers, firmware boot helpers, and common MAC initialization.

## Control flow
TX preparation validates skb length, falls back to global WCID if needed, stores the skb in TXWI cache space, consumes a DMA token, optionally requests periodic TX status for stations, allocates a mac80211 status packet ID, writes the connac2 TXWI, fills the hardware TX pointer block, and clears `tx_info->skb` so ownership moves to the queue. PCIe reset obtains driver ownership, frees pending TX SKBs, disables interrupts, marks MCU reset, wakes MCU waiters, purges MCU responses, disables workers/NAPI, releases TX tokens, resets WPDMA, re-enables RX NAPI, clears reset flags, restores interrupts, reruns firmware, reapplies EEPROM and MAC init, restarts the PHY, then re-enables TX NAPI/workers.

## Dependencies
The file depends on mt76 DMA/token APIs, connac2 TXWI/TXP writers, `mt7921e_driver_own()`, `mt7921_run_firmware()`, `mt7921_mcu_set_eeprom()`, `mt7921_mac_init()`, and `__mt7921_start()`. It is linked only into `mt7921e.o`.

## Integration points
`pci.c` references these functions in `drv_ops` and `mt792x_hif_ops`. TX status/free completion is later handled by common `mac.c`. Reset recovery rejoins the common initialization sequence after bus-level WPDMA reset.

## Risks
Token ownership is delicate: failure after token consumption must be paired with normal cleanup through later reset/free paths. Reset ordering must prevent IRQ/NAPI races while firmware and DMA are unavailable. The reset routine reinitializes `dev->mt76.token` after putting tokens; misuse could leak or double-free token state. TX status request throttling depends on per-station `last_txs`.

## Test/build signals
Build with `CONFIG_MT7921E`. Runtime signals include successful PCIe TX, TX status reporting, no token leaks under traffic, and recovery after firmware assert or manual reset. Stress tests should include heavy TX during reset and station teardown.
