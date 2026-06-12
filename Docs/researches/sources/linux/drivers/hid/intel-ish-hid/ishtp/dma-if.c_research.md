# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/dma-if.c

## Purpose
Provides ISHTP host DMA buffer allocation, slot tracking, and release helpers for DMA-based client message transfer.

## Important APIs/data structures
Exports `ishtp_cl_alloc_dma_buf()`, `ishtp_cl_free_dma_buf()`, `ishtp_cl_get_dma_send_buf()`, and `ishtp_cl_release_dma_acked_mem()`. Uses `dev->ishtp_host_dma_tx_buf`, `dev->ishtp_host_dma_rx_buf`, physical addresses, sizes, `ishtp_dma_tx_map`, `ishtp_dma_num_slots`, and `ishtp_dma_tx_lock`. Slots are `DMA_SLOT_SIZE` bytes.

## Control flow
Allocation creates 1 MiB coherent TX and RX DMA buffers, records physical addresses, derives slot count, allocates the TX bitmap, and initializes the lock. Send allocation scans for contiguous free slots, marks them used, and returns a virtual address. Ack release validates slot alignment and bitmap state, then clears the corresponding slots. Free releases coherent buffers and the bitmap.

## Dependencies
Depends on Linux DMA coherent allocation, `kcalloc`/`kfree`, spinlocks, `ishtp-dev.h`, and `client.h` constants.

## Integration points
HBM property completion calls allocation when DMA transfer is enabled, client TX requests DMA slots before sending `DMA_XFER`, and HBM DMA ack handling returns slots through `ishtp_cl_release_dma_acked_mem()`.

## Risks
`ishtp_cl_release_dma_acked_mem()` accepts `uint8_t size`, which can truncate larger acked lengths from `dma_xfer_hbm.msg_length`. Allocation does not unwind partially if TX succeeds but map or RX allocation fails. Slot accounting depends on firmware returning aligned and bounded acknowledgments.

## Test/build signals
Build requires DMA APIs and ISHTP device fields. Runtime signals include successful DMA buffer allocation, `DMA_BUFFER_ALLOC_RESPONSE`, no "No free DMA buffer" exhaustion under traffic, and no "Bad DMA Tx ack" errors.
