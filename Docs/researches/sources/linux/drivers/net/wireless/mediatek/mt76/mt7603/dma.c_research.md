# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/dma.c

## Purpose
This file initializes MT7603 DMA rings, routes received DMA SKBs by packet type, handles TX completion NAPI, and cleans up DMA resources.

## Important APIs/Data Structures
- `wmm_queue_map` maps mac80211 access categories to hardware TX queues.
- `mt7603_queue_rx_skb()` classifies RX descriptors into TX status, MCU events, loopback PS frames, or normal RX frames.
- `mt7603_rx_loopback_skb()` stores hardware-returned buffered power-save frames on per-station PS queues.
- `mt7603_dma_init()` attaches mt76 DMA ops and allocates TX, MCU, beacon, CAB, and RX rings.
- `mt7603_poll_tx()` drains TX completions and polls station airtime.
- `mt7603_dma_cleanup()` disables DMA and releases common DMA resources.

## Control Flow
Initialization disables WPDMA, resets indices/PSE client state, allocates AC/PSD/MCU/beacon/CAB TX rings, enables TX done interrupts, allocates MCU and main RX rings, initializes common queues, and enables TX NAPI. RX NAPI passes SKBs to `mt7603_queue_rx_skb()`, which dispatches by descriptor packet type.

## Dependencies
This file depends on common mt76 DMA helpers, MT7603 MAC descriptor definitions, MCU response handling, TX status parsing in `mac.c`, RX parsing in `mac.c`, interrupt helpers, and NAPI.

## Integration Points
`init.c` calls `mt7603_dma_init()` during hardware bring-up and `mt7603_dma_cleanup()` on unregister. `mt7603_drv_ops.rx_skb` points at `mt7603_queue_rx_skb()`, and `core.c` schedules RX/TX NAPI based on interrupts.

## Risks
RX packet type parsing assumes descriptor layout is valid. Loopback PS buffering can drop old frames when the per-station queue reaches 64 entries. Incorrect ring sizes or queue IDs break traffic class mapping, firmware commands, beacons, or CAB delivery.

## Test/Build Signals
Runtime signals include successful queue allocation, RX/TX interrupts, firmware command delivery over the MCU queue, TX completions freeing SKBs, normal RX frames reaching mac80211, and clean DMA shutdown without stuck busy bits.
