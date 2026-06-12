# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_beacon.c

## Purpose
Shared beacon SRAM programming and buffered broadcast/multicast queuing for mt76x02 devices. It abstracts slot offsets while allowing USB and MMIO bus code to supply different beacon operation backends.

## Important APIs/Data Structures
Important functions are `mt76x02_init_beacon_config`, `mt76x02_mac_set_beacon`, `mt76x02_mac_set_beacon_enable`, `mt76x02_resync_beacon_timer`, `mt76x02_update_beacon_iter`, and `mt76x02_enqueue_buffered_bc`. Data structures include `struct mt76x02_beacon_ops` and `struct beacon_bc_data`.

## Control Flow
Initialization disables beacon timers, enables sync mode, bypasses all beacon slots, and writes slot offsets. Enable/disable updates `beacon_mask`, gates TBTT bits, and calls bus-specific pre-TBTT/beacon callbacks. Update iteration collects mac80211 beacons, writes TXWI plus frame data to SRAM, and buffered BC collection marks MoreData until the last frame per VIF.

## Dependencies
Depends on mac80211 beacon/buffered-BC APIs, mt76 skb helpers, mt76 register accessors, shared MAC TXWI writer, and beacon register definitions.

## Integration Points
PCI pre-TBTT tasklets and USB hrtimer work both call these helpers. `bss_info_changed`, CSA handling, AP/P2P GO beaconing, and power-save buffered multicast delivery all integrate through this file.

## Risks
Slot size is fixed by bus backend; oversized beacon frames return `-ENOSPC`. Timer drift correction depends on periodic TBTT calls. Incorrect bypass mask or data count handling can corrupt beacon slots or buffered multicast sequencing.

## Test/Build Signals
Build requires shared beacon prototypes from `mt76x02.h`. Runtime test signals include AP beacon transmission, CSA completion, buffered multicast delivery, and absence of beacon-hang resets in MAC watchdog state.
