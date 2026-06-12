# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_usb_core.c

## Purpose
Shared USB data-path and beacon-timer support for mt76x02 devices. It formats USB DMA headers, prepares TX skbs with TXWI, strips USB/TXWI headers on completion, starts the USB MAC, and emulates pre-TBTT handling with an hrtimer/work item.

## Important APIs/Data Structures
Important APIs are `mt76x02u_mac_start`, `mt76x02u_skb_dma_info`, `mt76x02u_tx_prepare_skb`, `mt76x02u_tx_complete_skb`, `mt76x02u_init_beacon_config`, and `mt76x02u_exit_beacon_config`. It owns USB beacon constants `PRE_TBTT_USEC` and `N_BCN_SLOTS`.

## Control Flow
TX preparation pads 802.11 headers, writes TXWI before skb data, assigns status packet IDs, chooses management/EDCA qsel, adds WIV when needed, updates packet length EWMA, and prepends USB DMA info. Beacon work runs before TBTT, refreshes beacon SRAM, handles CSA, enqueues buffered BC frames into available slots, updates bypass mask, and rearms the timer.

## Dependencies
Depends on mt76 USB bulk framing expectations, shared MAC TXWI writer, beacon helpers, hrtimer/workqueue APIs, mac80211 interface iteration, and register definitions.

## Integration Points
Used by USB chip drivers through `drv_ops` and beacon initialization. It adapts shared mt76x02 MAC/beacon logic to USB, where there is no hardware pre-TBTT interrupt path.

## Risks
Beacon SRAM has only five USB slots here, so large beacons/buffered frames can exhaust capacity. Timer rearming must avoid races with stop/removal. TX skb headroom assumptions are critical to avoid slow copies or memory corruption.

## Test/Build Signals
Build requires mt76 USB and shared mt76x02 exports. Runtime signals include successful USB TX, tx status mapping, AP beaconing, CSA completion, and clean timer/work cancellation on stop/disconnect.
