# Research: sources/linux/drivers/net/wireless/broadcom/b43/dma.c

## Purpose
This file implements B43 DMA descriptor rings for transmit and receive. It supports 30-bit, 32-bit, and 64-bit DMA engines, initializes controller rings, maps and unmaps skbuffs and TX headers, handles TX status cleanup, receives frames, recycles RX buffers, manages queue backpressure, and exposes direct FIFO RX setup for PIO code.

## Important APIs and Data Structures
Important internal abstractions are `struct b43_dma_ops` implementations for 32-bit and 64-bit engines, `struct b43_dmaring`, descriptor metadata, and controller register helpers. Public functions are `b43_dma_init`, `b43_dma_free`, `b43_dma_tx`, `b43_dma_handle_txstatus`, `b43_dma_handle_rx_overflow`, `b43_dma_rx`, `b43_dma_tx_suspend`, `b43_dma_tx_resume`, and `b43_dma_direct_fifo_rx`.

Key helper groups include address translation (`b43_dma_address`), descriptor filling (`op32_fill_descriptor`, `op64_fill_descriptor`), ring setup/teardown (`b43_setup_dmaring`, `b43_destroy_dmaring`), controller reset/setup, RX buffer setup and poisoning, cookie generation/parsing, and priority-to-ring selection.

## Control Flow
Initialization detects engine type, sets the coherent DMA mask, obtains bus DMA translation bits, selects translation-word behavior, sets parity policy, creates five TX rings and one RX ring, and sets each controller up. TX selects multicast or QoS ring, checks stopped/full conditions, creates a TX header descriptor plus payload descriptor, maps both buffers, writes a cookie into the header, pokes the controller, and may stop the mac80211 queue when the ring is near full.

TX status parsing maps the firmware cookie back to a ring and slot, verifies in-order completion, unmaps header and payload descriptors, frees bounce buffers, reports status to mac80211, updates debug counters, clears stopped state, wakes queues, and queues TX work. RX polling compares the software slot against the hardware current slot, synchronizes each buffer for CPU, validates frame length and poison bytes, replaces the descriptor with a fresh skb, passes the old skb to `b43_rx`, and advances the hardware index.

## Dependencies
The file depends on DMA mapping APIs, PCI helpers, skbuffs, B43 bus abstraction, B43 core registers, `main.h`, `debugfs.h`, and `xmit.h`. It relies on firmware header format to choose RX frame offsets and on mac80211 for TX status and queue control.

## Integration Points
`main` initializes and tears down DMA through the public functions, calls TX from the data path, calls RX from interrupt handling, and passes TX status into `b43_dma_handle_txstatus`. `xmit` provides TX header generation and TX status conversion. PIO code can call `b43_dma_direct_fifo_rx` without a full DMA ring allocation.

## Risks
DMA address translation differs across bus and engine types, and mapping failure paths must correctly unmap or bounce. Ring full handling depends on `TX_SLOTS_PER_FRAME` matching descriptor usage. TX status out-of-order handling can leak or stall if firmware behavior differs too much; open-source firmware triggers restart in one severe case. RX poison detection and length checks protect against stale DMA but can drop traffic. Controller reset timeouts indicate hardware or bus failure.

## Test and Build Signals
Build coverage should include 32-bit and 64-bit DMA code paths and debug/non-debug builds. Runtime signals include successful DMA mask setup, `"<n>-bit DMA initialized"` debug output, working TX queue stop/wake behavior, valid TX status cookies, RX frames reaching `b43_rx`, no mapping failures, and clean ring destruction without leaked descriptors.
