# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_eth_com.c

## Purpose

This file implements ENA Ethernet datapath descriptor helpers for TX preparation, RX completion parsing, RX descriptor posting, completion-queue emptiness checks, and LLQ bounce-buffer management.

## Important APIs/Data Structures

- RX helpers include `ena_com_get_next_rx_cdesc()`, `ena_com_cdesc_rx_pkt_get()`, `ena_com_rx_cdesc_idx_to_ptr()`, `ena_com_rx_set_flags()`, and exported `ena_com_rx_pkt()`.
- TX helpers include descriptor allocation for regular host queues and LLQ queues, header copying into bounce buffers, LLQ line flushing, metadata descriptor creation, and exported `ena_com_prepare_tx()`.
- Exported `ena_com_add_single_rx_desc()` posts one RX buffer descriptor.
- Exported `ena_com_cq_empty()` checks whether the next RX completion descriptor is owned by the driver.
- The code uses queue state from `struct ena_com_io_sq`, `struct ena_com_io_cq`, `struct ena_com_tx_ctx`, `struct ena_com_rx_ctx`, and descriptor layouts from ENA eth IO definitions.

## Control Flow

TX preparation verifies queue direction, available SQ space, header size, and LLQ header requirements. It writes LLQ headers if needed, emits a metadata descriptor when metadata changed or meta caching is disabled, fills one or more TX descriptors with request ID, checksum/TSO flags, DMA addresses, lengths, phase, first/last/comp-request bits, advances the SQ tail, flushes any LLQ bounce buffer to device memory, and returns the number of hardware descriptors used.

RX completion processing reads phase-owned completion descriptors until it sees the last descriptor for a packet, preserving partial packet state when a full packet is not yet available. `ena_com_rx_pkt()` validates descriptor count, copies length/request IDs to the caller's RX context, updates the RX SQ completion pointer, extracts protocol/checksum/hash flags from the last completion descriptor, and reports descriptor count. RX posting fills a single first/last completion-request descriptor and advances the SQ tail.

## Dependencies

The file includes `ena_eth_com.h`, which provides datapath context declarations and inline helpers such as queue-space checks and metadata comparison. It uses structures and inline helpers from `ena_com.h` and bit masks from ENA Ethernet IO definitions.

## Integration Points

The ENA netdev TX path uses `ena_com_prepare_tx()` after mapping packet buffers. The RX refill path uses `ena_com_add_single_rx_desc()`. NAPI or interrupt-driven RX handling uses `ena_com_rx_pkt()` and `ena_com_cq_empty()`. Queue allocation and LLQ configuration are prepared by `ena_com.c`.

## Risks

Correctness depends on phase-bit ownership, memory barriers before reading descriptors and before copying LLQ bounce buffers, queue depths being powers of two, and accurate `dma_addr_bits`. LLQ mode requires a push header and can return `-ENOSPC` if burst limits are exceeded. The RX multi-descriptor state machine must handle partial packets correctly or it can desynchronize completion parsing. TX metadata caching must stay consistent with checksum/TSO context.

## Test/Build Signals

Build confirms descriptor field names and datapath context APIs. Runtime signals include successful TX with regular queues and LLQ, correct descriptor counts returned to callers, RX packets with multi-descriptor completions, checksum/hash flags propagated, RX refill posting, CQ empty checks, and stress traffic across queue wraparound boundaries.
