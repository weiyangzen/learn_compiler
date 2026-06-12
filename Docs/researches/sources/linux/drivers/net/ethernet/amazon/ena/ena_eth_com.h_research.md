# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_eth_com.h

## Purpose
`ena_eth_com.h` defines the per-packet transmit and receive contexts used by the ENA ethernet data path and provides fast inline helpers around ENA submission/completion queues. It is the bridge between `ena_netdev.c`/`ena_xdp.c` packet handling and the lower `ena_com` queue implementation.

## Important APIs/data structures
`struct ena_com_tx_ctx` carries TX metadata, DMA buffer list, optional LLQ push header, protocol indexes, checksum/TSO flags, request id, buffer count, and header length into `ena_com_prepare_tx()`.

`struct ena_com_rx_ctx` carries RX completion output: buffer info array, parsed L3/L4 protocol, checksum status, fragmentation flag, RSS hash, descriptor count, maximum buffer count, and packet offset.

Public functions declared here are `ena_com_prepare_tx()`, `ena_com_rx_pkt()`, `ena_com_add_single_rx_desc()`, and `ena_com_cq_empty()`. Inline helpers include queue space accounting, LLQ doorbell decisions, doorbell writes, interrupt unmask writes, NUMA hint writes, completion acknowledgements, CQ head advancement, and TX completion request id extraction.

## Control flow
TX callers populate `ena_com_tx_ctx`, call `ena_com_is_doorbell_needed()` for LLQ burst pacing, then call `ena_com_prepare_tx()`. After successful preparation, callers ring the SQ doorbell through `ena_com_write_sq_doorbell()` via `ena_ring_tx_doorbell()`.

TX completion polling calls `ena_com_tx_comp_req_id_get()`, which checks the completion descriptor phase bit, applies `dma_rmb()`, validates `req_id < q_depth`, advances the CQ head, and returns the request id to the driver.

RX refill calls `ena_com_add_single_rx_desc()` and then doorbells the RX SQ. RX completion processing calls `ena_com_rx_pkt()` and consumes the returned `ena_com_rx_ctx`.

## Dependencies
This header depends on `ena_com.h` for queue types, LLQ metadata, ENA device accessors, and buffer structures. It depends on `ena_eth_io_defs.h` indirectly for descriptor and protocol definitions, and on Linux MMIO/barrier primitives such as `writel()`, `READ_ONCE()`, and `dma_rmb()`.

## Integration points
`ena_netdev.c` uses these helpers in `ena_xmit_common()`, TX cleanup, RX refill, RX polling, interrupt unmasking, and NUMA updates. `ena_xdp.c` uses the same TX context path for XDP frames. The inline LLQ helpers integrate with device placement policy values from the admin layer.

## Risks
Queue index arithmetic assumes ring depths are power-of-two compatible and that producer/consumer counters wrap as expected. Completion phase handling is sensitive to memory ordering; removing `dma_rmb()` could expose stale descriptor fields. Invalid request ids trigger device reset because they imply queue corruption or device/driver state divergence. LLQ burst accounting is intentionally approximate, so future changes to LLQ descriptor packing must preserve the margin in `ena_com_sq_have_enough_space()` and `ena_com_is_doorbell_needed()`.

## Test/build signals
Build coverage comes from compiling the ENA driver users of this header. Runtime signals include successful TX/RX traffic, no invalid request id resets, correct ethtool queue stats, and stable operation in both host placement and LLQ placement modes. Interrupt moderation and NUMA hint behavior can be observed through NAPI progress and absence of missing-interrupt watchdog resets.
