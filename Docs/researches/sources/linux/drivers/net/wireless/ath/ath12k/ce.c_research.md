# Research: sources/linux/drivers/net/wireless/ath/ath12k/ce.c

## Purpose

`ce.c` implements ath12k host Copy Engine management. It allocates CE descriptor rings, initializes HAL SRNGs, posts receive buffers, reaps completed receive and transmit descriptors, sends skbs through CE source rings, and cleans up DMA buffers during teardown or recovery. The file is the bridge between higher-level HTC/WMI/DP users and low-level HAL ring descriptors.

## Important APIs and Data Structures

Exported entry points include `ath12k_ce_alloc_pipes()`, `ath12k_ce_init_pipes()`, `ath12k_ce_send()`, `ath12k_ce_per_engine_service()`, `ath12k_ce_poll_send_completed()`, `ath12k_ce_rx_post_buf()`, `ath12k_ce_cleanup_pipes()`, `ath12k_ce_free_pipes()`, `ath12k_ce_get_attr_flags()`, and `ath12k_ce_get_shadow_config()`. The main structures are `struct ath12k_ce_pipe`, `struct ath12k_ce_ring`, `struct ath12k_ce`, and hardware configuration from `ab->hw_params->host_ce_config[]`.

The implementation uses skb control blocks from `ATH12K_SKB_CB()` and `ATH12K_SKB_RXCB()` to store DMA addresses. Ring position tracking is split between HAL SRNG state and driver-owned `sw_index`/`write_index` fields in `ath12k_ce_ring`.

## Control Flow

Allocation starts in `ath12k_ce_alloc_pipes()`, which initializes the global CE lock, fills per-pipe metadata, and calls `ath12k_ce_alloc_pipe()` for configured source and destination rings. `ath12k_ce_alloc_ring()` allocates a flexible ring object and a DMA-coherent descriptor region aligned to `CE_DESC_RING_ALIGN`.

Initialization begins with shadow-register setup, then `ath12k_ce_init_pipes()` calls `ath12k_ce_init_ring()` for each source, destination, and destination-status ring. `ath12k_ce_init_ring()` creates HAL SRNGs and configures MSI interrupt parameters unless `CE_ATTR_DIS_INTR` is set.

Receive flow posts buffers with `ath12k_ce_rx_post_pipe()`, which allocates skbs, maps them for `DMA_FROM_DEVICE`, stores the DMA address in the skb RX control block, and enqueues descriptors with `ath12k_ce_rx_buf_enqueue_pipe()`. Interrupt or service handling calls `ath12k_ce_recv_process_cb()`, which repeatedly reaps status descriptors via `ath12k_ce_completed_recv_next()`, unmaps each skb, validates the length, queues completed skbs locally, invokes `pipe->recv_cb()`, and then replenishes receive buffers.

Transmit flow uses `ath12k_ce_send()` to optionally poll completions for interrupt-disabled CEs, check crash flush state, reserve a source descriptor, write the DMA address/length/transfer id, and store the skb in the source ring. Completion handling calls `ath12k_ce_send_done_cb()`, which reaps source descriptors with `ath12k_ce_completed_send_next()`, unmaps `DMA_TO_DEVICE`, and frees the skb.

## Dependencies

This file depends on HAL SRNG and CE descriptor helpers, HIF MSI helpers, DMA mapping APIs, skb allocation/freeing, timers, and ath12k logging. It reads hardware CE configuration from `struct ath12k_hw_params` through `ab->hw_params`. It relies on `core.h` inline skb control block helpers and on receive callbacks configured in CE attributes.

## Integration Points

Core startup calls CE allocation and initialization before firmware-ready data-path setup. Interrupt handlers or poll paths call `ath12k_ce_per_engine_service()` for a CE id. HTC/WMI/DP transmit paths use `ath12k_ce_send()`. Recovery and teardown call cleanup/free helpers. QMI firmware startup consumes CE shadow register data populated by `ath12k_ce_get_shadow_config()`.

## Risks

Ring index and HAL SRNG state must stay synchronized; missed updates can leak skbs or corrupt descriptor ownership. Receive posting maps `skb->len + skb_tailroom(skb)`, so invalid skb layout or unexpected firmware length is guarded only at completion. Partial initialization failures contain comments noting that some initialized rings are not explicitly unwound inside `ath12k_ce_init_pipes()`. Source-ring cleanup only polls interrupt-disabled CEs and contains a note questioning whether all TX buffers should be cleaned. Locking spans `ab->ce.ce_lock` and per-SRNG locks, so lock ordering must remain consistent.

## Test and Build Signals

Build coverage requires `CONFIG_ATH12K` and HAL/HIF symbols used by the file. Runtime signals include CE debug logs under `ATH12K_DBG_CE`, warnings for RX DMA map failures, unexpected RX lengths, failed ring setup, failed RX posting, and boot failures from `ath12k_core_qmi_firmware_ready()` if CE initialization fails. Useful stress coverage would exercise firmware boot, WMI/HTC traffic, interrupt-disabled CE polling, RX replenishment retry timer behavior, and crash recovery cleanup.
