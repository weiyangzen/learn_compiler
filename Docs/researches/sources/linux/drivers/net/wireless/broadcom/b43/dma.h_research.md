# Research: sources/linux/drivers/net/wireless/broadcom/b43/dma.h

## Purpose
This header defines B43 DMA controller register layouts, descriptor formats, ring constants, metadata, operations, and public DMA data-path APIs.

## Important APIs and Data Structures
The file defines interrupt reason bits, 32-bit and 64-bit DMA controller register offsets and bit fields, `struct b43_dmadesc32`, `struct b43_dmadesc64`, `struct b43_dmadesc_generic`, ring memory sizes, RX frame offsets and buffer sizes for firmware formats, TX/RX slot counts, pointer poison helpers, `struct b43_dmadesc_meta`, `struct b43_dma_ops`, `enum b43_dmatype`, `enum b43_addrtype`, and `struct b43_dmaring`.

Public APIs include `b43_dma_init`, `b43_dma_free`, `b43_dma_tx_suspend`, `b43_dma_tx_resume`, `b43_dma_tx`, `b43_dma_handle_txstatus`, `b43_dma_handle_rx_overflow`, `b43_dma_rx`, and `b43_dma_direct_fifo_rx`. Inline helpers `b43_dma_read` and `b43_dma_write` access controller registers relative to a ring base.

## Control Flow
The header establishes the fields used by `dma.c` to allocate a ring, fill descriptors through low-level ops, track slots and metadata, control TX suspension/resume, and handle RX/TX interrupts. The flexible `meta[]` array ties each descriptor slot to skb, DMA address, and frame-finality state.

## Dependencies
It includes `b43.h` and Linux error helpers. It depends on skbuff, DMA address types, B43 TX status, and B43 core register access wrappers.

## Integration Points
This is the public contract between B43 core interrupt/data-path code and the DMA implementation. `b43.h` embeds `struct b43_dma` pointers to rings defined here, and implementation code uses the constants to program hardware registers.

## Risks
Register bit definitions are hardware ABI and must remain exact. Slot counts and descriptor counts must align with implementation assumptions. RX buffer sizes depend on firmware header format. Poison pointers must never be treated as real skbuffs.

## Test and Build Signals
Compilation validates descriptor struct usage and public prototypes. Runtime validation includes correct DMA controller setup, correct ring index arithmetic, RX frame offsets matching firmware, TX status cookies mapping into valid slots, and no DMA pointer poison misuse warnings.
