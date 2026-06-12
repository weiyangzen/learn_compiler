# Research: sources/linux/drivers/net/wireless/ath/wil6210/txrx_edma.c

## Purpose

`txrx_edma.c` implements the enhanced DMA backend for wil6210. It replaces legacy descriptor-owned completions with RX/TX status rings, uses an RX buffer-ID pool, supports compressed or extended RX status messages, handles RX chaining/coalescing, maps enhanced TX descriptors including TSO, and registers EDMA-specific implementations into `wil->txrx_ops`.

## Important APIs and Data Structures

- Status ring lifecycle: `wil_sring_alloc()`, `wil_sring_free()`, `wil_init_rx_sring()`, and `wil_tx_init_edma()` allocate coherent TX/RX status rings and configure them through WMI.
- Descriptor ring lifecycle: `wil_ring_alloc_desc_ring()`, `wil_ring_free_edma()`, `wil_init_rx_desc_ring()`, `wil_ring_init_tx_edma()`, and `wil_ring_init_bcast_edma()` allocate enhanced descriptor rings.
- RX buffer management: `wil_init_rx_buff_arr()`, `wil_free_rx_buff_arr()`, `wil_move_all_rx_buff_to_free_list()`, `wil_ring_alloc_skb_edma()`, and `wil_rx_refill_edma()` maintain `wil->rx_buff_mgmt` active/free lists and buffer IDs.
- RX completion: `wil_sring_reap_rx_edma()` consumes RX status messages, validates buffer IDs, unmaps SKBs, coalesces chained buffers, stores status in `skb->cb`, and returns complete packets; `wil_rx_handle_edma()` services all RX status rings.
- TX completion: `wil_tx_sring_handler()` consumes TX status messages, releases enhanced descriptors, accounts stats and latency, handles EAPOL completion, and updates status-ring hardware tails.
- TX descriptor generation: `wil_tx_desc_map_edma()`, `wil_tx_desc_unmap_edma()`, `wil_tx_tso_gen_desc()`, and `__wil_tx_ring_tso_edma()` map buffers and set enhanced TSO/checksum fields.
- Backend registration: `wil_init_txrx_ops_edma()` fills `struct wil_txrx_ops` with EDMA operations.

## Control Flow

EDMA TX initialization allocates one TX status ring, configures it through `wil_wmi_tx_sring_cfg()`, sets descriptor-ready polarity, and stores `wil->tx_sring_idx`. Per-peer TX descriptor rings are allocated later by `wil_ring_init_tx_edma()` and registered with firmware via `wil_wmi_tx_desc_ring_add()`.

EDMA RX initialization validates status mode, sizes the status ring larger than the descriptor ring, configures default RX offload, allocates one or more RX status rings, allocates the RX descriptor ring, bounds the buffer-ID count, allocates the RX buffer array, and posts initial descriptors through `wil_rx_refill_edma()`.

RX interrupt/NAPI handling calls `wil_rx_handle_edma()`, iterating all RX status rings. Each ready status is read with descriptor-ready polarity ordering, its buffer ID maps back to `wil->rx_buff_mgmt.buff_arr`, the SKB is unmapped and returned to the free-ID list, fragmented buffers are coalesced until EOP, status is copied into `skb->cb`, and the completed SKB goes either directly to `wil_netif_rx_any()` for hardware reordering or to `wil_rx_reorder()` for software reordering. Status-ring hardware tails are written after processing.

TX completion reads status messages while the descriptor-ready bit matches `sring->desc_rdy_pol`. For each status, it finds the descriptor ring, validates ring/VIF state, unmaps the reported number of descriptors from `swtail`, accounts success or error by `msg.status`, consumes the SKB on the descriptor carrying it, and periodically writes the status-ring tail.

## Dependencies

The file includes Linux Ethernet/module/prefetch/types/list/IP headers and the local `wil6210.h`, `txrx_edma.h`, `txrx.h`, and `trace.h`. It depends on EDMA structures and accessors from `txrx_edma.h`, common rings and driver state from `wil6210.h`, and shared helper functions from `txrx.c` such as `wil_netif_rx_any()`, `wil_rx_reorder()`, `reverse_memcmp()`, `wil_tx_complete_handle_eapol()`, `wil_tx_latency_calc()`, and `wil_update_net_queues()`.

Firmware dependencies are the EDMA WMI declarations in `wil6210.h`: `wil_wmi_tx_sring_cfg()`, `wil_wmi_cfg_def_rx_offload()`, `wil_wmi_rx_sring_add()`, `wil_wmi_rx_desc_ring_add()`, `wil_wmi_tx_desc_ring_add()`, `wil_wmi_bcast_desc_ring_add()`, and `wmi_addba_rx_resp_edma()`.

## Integration Points

- `wil_init_txrx_ops_edma()` is the switch point that installs EDMA behavior into the common driver.
- Interrupt code can call `wil_tx_sring_handler()` for TX status rings and `wil_rx_handle_edma()` for RX status rings.
- Generic TX selection in `txrx.c` still enqueues normal non-TSO packets through `wil->txrx_ops.tx_desc_map`; EDMA supplies the enhanced descriptor mapper.
- RX status format selection is controlled by `wil->use_compressed_rx_status` and must agree with software/hardware reordering policy.
- `wil->rx_buff_mgmt`, `wil->srings`, `wil->ring_rx`, and `wil->ring_tx[]` are the core shared state exchanged with the rest of the driver.

## Risks

- Buffer-ID correctness is critical: ID 0 is invalid, IDs index `buff_arr`, and corrupt or delayed IDs cause status skipping and counter increments.
- RX chaining uses `sring->rx_data.skb` and `skipping`; any lost EOP can drop a chain or leak/coalesce incorrectly.
- Compressed RX status cannot support software reordering because frame type, sequence, and BAR data are missing; initialization rejects that combination.
- TX status handling uses `vif` after the processing loop to wake queues; if only invalid statuses are seen before any valid VIF assignment, that path needs careful compiler/runtime scrutiny.
- DMA unmap depends on `ctx->mapped_as` and descriptor length matching the original map.
- EDMA has several near-duplicate descriptor-generation paths for normal TX and TSO; copy/paste changes should be validated against both paths.

## Test and Build Signals

- Build coverage should compile EDMA with both compressed and extended RX status definitions.
- Initialization tests should exercise invalid ring orders, `rx_buff_id_count` clamping, multiple RX status rings, and failure unwind paths.
- RX tests should cover corrupt buffer IDs, missing SKBs, short/large frames, chained EOP and non-EOP buffers, data-offset compensation, BAR handling in software reorder mode, and hardware-reorder direct delivery.
- TX tests should cover TX status batches, invalid ring IDs, disabled rings, nonzero TX status errors, queue wake after completions, and TSO descriptors over head/frags.
- Runtime counters of interest include `invalid_buff_id_cnt`, `free_list_empty_cnt`, per-station TX/RX stats, `rx_short_frame`, `rx_large_frame`, `rx_key_error`, `rx_amsdu_error`, and `rx_csum_err`.
