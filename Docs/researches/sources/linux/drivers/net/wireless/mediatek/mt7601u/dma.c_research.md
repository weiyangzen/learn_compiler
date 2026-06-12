# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/dma.c

## Purpose
This file implements the MT7601U USB DMA data path: RX URB aggregation parsing, TX URB submission/completion, tasklet-driven RX/TX status processing, and DMA queue allocation/cleanup.

## Important APIs/Data Structures
Exports include `mt7601u_dma_enqueue_tx`, `mt7601u_dma_init`, and `mt7601u_dma_cleanup`. It uses `struct mt7601u_rx_queue`, `struct mt7601u_tx_queue`, `struct mt7601u_dma_buf_rx`, `struct mt7601u_dma_buf_tx`, USB URBs, pages, SKBs, and DMA header helpers from `dma.h`.

## Control Flow
RX setup allocates pages and URBs, submits all RX URBs, and completion queues entries to an RX tasklet. The tasklet parses one or more DMA segments from an URB, extracts RXWI/FCE metadata, builds SKBs, passes them to mac80211 via `ieee80211_rx_list`, and resubmits the URB. TX wraps SKBs with DMA headers, submits them to endpoint-specific queues, stops mac80211 queues when full, and completion moves SKBs to a done queue for TX status reporting.

## Dependencies
Dependencies include Linux USB APIs, tasklets, mac80211 RX/TX status, MT7601U MAC RX processing, `trace.h`, and queue constants from `usb.h`/`dma.h`.

## Integration Points
`init.c` starts DMA during hardware initialization, `tx.c` feeds SKBs into `mt7601u_dma_enqueue_tx`, and MAC/status code consumes TX completions and RX metadata.

## Risks
RX aggregation parsing must validate DMA lengths before advancing through the page. URB completion ordering is assumed by ring `start`/`end` indices. Removal paths must poison URBs and kill tasklets to avoid use-after-free.

## Test/Build Signals
Runtime signals include RX packet delivery, TX completions with mac80211 status, queue wake/stop behavior, trace events for RX aggregation/TX DMA done, and clean cleanup on unplug.
