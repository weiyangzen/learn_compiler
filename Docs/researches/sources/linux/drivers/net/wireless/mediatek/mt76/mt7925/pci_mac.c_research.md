# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/pci_mac.c

## Purpose
This file implements PCIe-specific MT7925 transmit preparation, token cleanup, and MAC reset recovery. It adapts the generic mt76 TX token/TXWI model to MT7925 PCIe rings and rebuilds firmware/MAC state after a reset.

## Important APIs/Data Structures
Important functions are `mt7925e_tx_prepare_skb()`, `mt7925_tx_token_put()`, and `mt7925e_mac_reset()`. The TX path uses `mt76_txwi_cache`, `mt76_connac_hw_txp`, `mt76_wcid`, `ieee80211_tx_info`, and the driver TXWI layout declared in the PCI probe.

## Control Flow
`mt7925e_tx_prepare_skb()` rejects too-short frames, selects a global WCID when needed, consumes a token, periodically requests TX status for stations, records the skb for status tracking, writes MT7925 TXWI metadata, fills the hardware TXP descriptor, and hands skb ownership to the queue layer. `mt7925_tx_token_put()` walks the token IDR and frees all cached TXWI entries during teardown or reset. `mt7925e_mac_reset()` takes driver ownership, disables interrupts/NAPI/workers, purges MCU responses, resets tokens and WPDMA, reenables NAPI/interrupts, reloads firmware/eeprom/MAC state, restarts the PHY, and clears reset flags.

## Dependencies
It depends on shared MT792x DMA/PM helpers, mt76 token/status helpers, MT7925 MAC TXWI/free helpers, firmware load APIs, and PCIe interrupt masks from the register headers.

## Integration Points
The TX preparation function is wired into the PCIe `mt76_driver_ops`. The reset function is exposed through PCIe `hif_ops.reset` and is used by shared `mt792x_reset()` scheduling.

## Risks
TX token accounting must stay balanced with `token_count` and IDR destruction. Reset ordering is sensitive: interrupts and NAPI are disabled before WPDMA reset, then firmware is reloaded before MAC restart. Failing any step can leave queues active while MCU state is invalid.

## Test/Build Signals
Compile coverage comes from the PCIe MT7925 module. Runtime signals include successful TX under station and global WCID cases, no token leaks during remove/reset, and recovery after firmware assert or WPDMA reset.
