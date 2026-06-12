# Research: sources/linux/drivers/net/wireless/mediatek/mt76/dma.c

## Purpose

This file implements common mt76 DMA queue operations for TX and RX rings. It manages TXWI/RXWI caches, descriptor allocation/reset, TX mapping and completion cleanup, RX buffer refill and polling, WED/RRO/NPU queue variants, NAPI device setup, and global DMA cleanup.

## Important APIs and Data Structures

- `mt76_get_rxwi()`, `mt76_put_txwi()`, `mt76_put_rxwi()`, and `mt76_free_pending_rxwi()` manage cached TXWI/RXWI wrapper objects.
- `mt76_dma_queue_reset()` resets descriptors, indices, magic counters, and hardware ring state.
- `mt76_dma_rx_fill()` refills RX queues with page-pool buffers.
- `mt76_dma_rx_poll()` is the exported NAPI poll function.
- `mt76_dma_attach()` installs `mt76_dma_ops` into `dev->queue_ops`.
- `mt76_dma_cleanup()` disables workers/NAPI, flushes TX/RX queues, tears down WED, frees caches, and releases dummy netdevices.
- `mt76_dma_ops` supplies common queue operations: init, alloc, reset, TX enqueue, TX cleanup, RX init, RX cleanup/reset, and kick.

## Control Flow

TXWI allocation first tries per-device caches and falls back to DMA-mapped allocation. TX enqueue maps the TXWI, SKB head, and fragments, calls the chip driver's `tx_prepare_skb()`, writes DMA descriptors, and kicks the queue. Raw TX uses a simplified one-buffer path.

TX cleanup reads the hardware DMA index unless flushing, unmaps descriptor buffers, notifies mt76 queue completion, returns TXWIs to cache when appropriate, and wakes `dev->tx_wait` when the queue drains.

RX queue allocation sets ring register pointers, descriptor count, buffer size, queue index, descriptor format, page pool, optional NPU/WED setup, and initial reset. RX refill obtains page-pool buffers, computes DMA addresses, adds descriptors, and kicks the queue.

RX polling calls `mt76_dma_rx_process()`, which dequeues completed descriptors, handles WED/RRO/NPU special formats, checks drop flags, assembles multi-fragment packets, builds recyclable SKBs, stores descriptor info in `skb->cb`, and passes completed SKBs to the chip driver's `rx_skb()`. After processing, it refills RX buffers.

Global initialization creates dummy netdevices for RX and TX NAPI context, stores back-pointers to `struct mt76_dev`, initializes WED reset completions, and enables NAPI on non-RRO RX queues.

## Dependencies

The file depends on Linux DMA mapping, page pool, NAPI, netdevice helpers, SKB/page-frag APIs, WED/NPU integration helpers, mt76 queue structures, and chip-driver callbacks such as `tx_prepare_skb()`, `rx_skb()`, `rx_check()`, `rx_rro_ind_process()`, and `rx_rro_add_msdu_page()`.

It includes `mt76.h`, `dma.h`, and `mt76_connac.h`; many descriptor bits and queue type predicates are declared outside this file.

## Integration Points

- mt76 core/chip probe paths call `mt76_dma_attach()` and then use `dev->queue_ops`.
- NAPI calls `mt76_dma_rx_poll()` for RX queue processing.
- TX paths call queue ops to map SKBs into DMA rings.
- WED and NPU code can override register access and descriptor semantics.
- Page pool ownership crosses RX refill, RX processing, fragment assembly, and cleanup.

## Risks

- Descriptor ownership and queue indices require strict memory barriers and correct `Q_READ`/`Q_WRITE` behavior for MMIO, WED, and NPU paths.
- RX token handling for WED/RRO must release tokens exactly once and return page-pool buffers on repeat/old/drop indications.
- Fragmented RX assembly must free partial `q->rx_head` on size or allocation errors.
- TX error paths must unmap every mapped fragment and report status back to mac80211.
- Cleanup order must disable workers/NAPI before tearing down queues and page pools.

## Test/Build Signals

Build coverage comes from `dma.o` in the mt76 core and optional WED/NPU configurations. Runtime validation should cover TX enqueue/cleanup under queue pressure, raw MCU/test traffic, RX refill/poll, fragmented RX, NAPI completion, WED/RRO queues, NPU queues, device reset, and module unload cleanup without DMA leaks or page-pool warnings.
