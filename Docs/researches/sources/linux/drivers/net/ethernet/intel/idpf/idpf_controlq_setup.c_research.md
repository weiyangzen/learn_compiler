# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_controlq_setup.c

## Purpose

This file allocates and frees DMA resources for IDPF control queue rings and buffers. It isolates descriptor-ring and RX buffer setup/teardown from the control queue operational logic.

## Important APIs/Data Structures

- Public APIs: `idpf_ctlq_alloc_ring_res()` and `idpf_ctlq_dealloc_ring_res()`.
- Internal helpers allocate/free descriptor rings and queue buffer arrays.
- `struct idpf_ctlq_info` provides ring size, buffer size, queue type, descriptor DMA memory, and buffer information arrays.
- `idpf_alloc_dma_mem()` and `idpf_free_dma_mem()` perform the actual DMA memory operations.

## Control Flow

`idpf_ctlq_alloc_ring_res()` first allocates the descriptor ring. It then calls `idpf_ctlq_alloc_bufs()`, which skips DMA buffer allocation for mailbox TX queues and allocates pointer arrays plus `ring_size - 1` DMA buffers for RX queues. On failure it unwinds already allocated buffers and frees the descriptor ring.

`idpf_ctlq_dealloc_ring_res()` frees buffer information and DMA buffers, then frees the descriptor ring. RX queues free each posted DMA buffer; TX queues free only the software message pointer array because upper layers own TX payload buffers.

## Dependencies

The file includes `idpf_controlq.h` for queue structures and allocation helper prototypes. It depends on DMA allocation helpers and kernel memory allocation functions.

## Integration Points

`idpf_controlq.c` calls these functions during `idpf_ctlq_add()`, `idpf_ctlq_shutdown()`, and remove/deinit paths. The initialized buffers are later posted to hardware by `idpf_ctlq_init_rxq_bufs()` and recycled by `idpf_ctlq_post_rx_buffs()`.

## Risks

The RX path intentionally allocates one fewer buffer than descriptors so ring accounting can distinguish full from empty; changing that relationship can break queue operation. TX payload buffers are not freed here, so callers must clean completions before teardown or own any remaining buffers. Error unwinding must not free the failed allocation slot twice.

## Test/Build Signals

Build with IDPF enabled and run mailbox bring-up/teardown under failure injection if available. Memory-leak and DMA-debug tooling should show descriptor rings and RX buffers are freed on initialization failure and driver removal.
