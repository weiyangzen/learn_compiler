# Research: sources/linux/drivers/net/wireless/ath/wil6210/txrx_edma.h

## Purpose

`txrx_edma.h` defines the enhanced DMA hardware interface for wil6210. It provides EDMA ring sizing defaults, status/error constants, enhanced TX/RX descriptor layouts, RX/TX status message layouts, inline status decoders, enhanced DMA address helpers, and public EDMA entry-point prototypes.

## Important APIs and Data Structures

- Ring constants: `WIL_RX_SRING_SIZE_ORDER_DEFAULT`, `WIL_TX_SRING_SIZE_ORDER_DEFAULT`, `WIL_RX_BUFF_ARR_SIZE_DEFAULT`, `WIL_DEFAULT_RX_STATUS_RING_ID`, `WIL_RX_DESC_RING_ID`, `WIL_RX_STATUS_IRQ_IDX`, and `WIL_TX_STATUS_IRQ_IDX`.
- Enhanced descriptors: `struct wil_ring_rx_enhanced_mac`, `struct wil_ring_rx_enhanced_dma`, `struct wil_rx_enhanced_desc`, `struct wil_ring_tx_enhanced_dma`, `struct wil_ring_tx_enhanced_mac`, and `struct wil_tx_enhanced_desc`.
- Status messages: `struct wil_ring_tx_status`, `struct wil_rx_status_compressed`, `struct wil_rx_status_extension`, and `struct wil_rx_status_extended`.
- RX status accessors: `wil_rx_status_get_length()`, `wil_rx_status_get_mcs()`, `wil_rx_status_get_flow_id()`, `wil_rx_status_get_cid()`, `wil_rx_status_get_tid()`, `wil_rx_status_get_eop()`, `wil_rx_status_get_mid()`, `wil_rx_status_get_checksum()`, `wil_rx_status_get_security()`, and related helpers.
- Address helpers: `wil_desc_set_addr_edma()`, `wil_tx_desc_get_addr_edma()`, and `wil_rx_desc_get_addr_edma()` support 64-bit DMA addresses by adding `addr_high_high`.
- Public prototypes: `wil_configure_interrupt_moderation_edma()`, `wil_tx_sring_handler()`, `wil_rx_handle_edma()`, and `wil_init_txrx_ops_edma()`.

## Control Flow

The header is declarative, but its accessors define EDMA runtime behavior. RX completion code reads a status element into `skb->cb`, checks descriptor-ready polarity outside this header, extracts buffer ID and length, derives CID/TID from DLPF hit or miss flow-ID encoding, validates EOP, obtains MID, computes checksum state, and exposes security/key information for replay checks.

TX completion code uses `struct wil_ring_tx_status` to identify a descriptor ring, count completed descriptors, inspect status, and account MCS. TX enqueue code uses enhanced descriptor structs plus bit-position constants to set QID, EOP, TSO descriptor type, segmentation, checksum insertion, pseudo-header calculation, L4 type, and MSS.

## Dependencies

The header includes `wil6210.h` for `struct wil6210_priv`, `struct wil_status_ring`, `struct wil_net_stats`, `struct wil_ring`, `struct wil_ring_dma_addr`, `WIL_GET_BITS()`, and ring size limits. It is included by `txrx.h` and `txrx_edma.c`, so its types also become part of the common descriptor unions.

## Integration Points

- `txrx_edma.c` is the direct implementation consumer for all EDMA descriptors and status helpers.
- `txrx.h` embeds `struct wil_tx_enhanced_desc` and `struct wil_rx_enhanced_desc` in descriptor unions, making this header part of the shared ring ABI.
- Interrupt code uses the exported EDMA RX/TX handlers declared here.
- WMI setup code must agree with the ring IDs and status-ring element sizes defined here.

## Risks

- The compressed RX status format lacks fields needed by software reorder; the C implementation rejects compressed status when `use_rx_hw_reordering` is false.
- DLPF miss/hit CID/TID extraction uses different bit layouts; wrong handling misattributes packets and crypto state.
- `wil_rx_status_get_data_offset()` accepts only encoded offsets 0 and 3; unexpected values cause RX drops.
- `wil_rx_status_get_retry()` always returns 1 because EDMA lacks retry metadata, which biases duplicate/reorder handling conservatively.
- `wil_rx_status_get_key_id()` exposes only one key-id bit from compressed status, unlike legacy two-bit key IDs.
- Because this header defines packed hardware ABI structs, compiler packing, endian conversion, and field-size changes are high risk.

## Test and Build Signals

- Compile-time checks should verify packed descriptor/status sizes expected by allocation and `skb->cb` usage.
- Unit-style decoder tests should cover DLPF hit and miss flow IDs, MID-valid and default-MID cases, checksum combinations, data-offset encodings, EOP, security, and buffer ID extraction.
- EDMA integration tests should validate TX/RX status ring wrap by checking `desc_rdy_pol` toggling in the C implementation.
- Build coverage must include both compressed and extended status users because several accessors branch on `wil->use_compressed_rx_status`.
