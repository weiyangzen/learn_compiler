# Research: sources/linux/drivers/gpu/drm/radeon/ni_dma.c

## Purpose

`ni_dma.c` implements Cayman/Southern Islands asynchronous DMA ring support for the Radeon driver. It manages two DMA engines, ring read/write pointers, indirect-buffer submission, startup/shutdown, lockup checks, VM page-table update packets, IB padding, and DMA-side VM TLB flush commands.

## Important APIs/Data Structures

- `cayman_dma_get_rptr()`, `cayman_dma_get_wptr()`, and `cayman_dma_set_wptr()` read/write DMA ring pointers, using writeback memory when enabled and DMA0/DMA1 register offsets otherwise.
- `cayman_dma_ring_ib_execute()` emits a DMA indirect-buffer packet, including writeback next-rptr support and required 8-DW alignment padding.
- `cayman_dma_stop()`, `cayman_dma_resume()`, and `cayman_dma_fini()` control DMA ring hardware and ring object lifetime.
- `cayman_dma_is_lockup()` maps ring index to `RADEON_RESET_DMA` or `RADEON_RESET_DMA1` and delegates reset-mask evaluation to `cayman_gpu_check_soft_reset()`.
- VM update helpers are `cayman_dma_vm_copy_pages()`, `cayman_dma_vm_write_pages()`, `cayman_dma_vm_set_pages()`, `cayman_dma_vm_pad_ib()`, and `cayman_dma_vm_flush()`.
- Main data structures are `struct radeon_device`, `struct radeon_ring`, and `struct radeon_ib`; packet construction relies on `DMA_PACKET`, `DMA_IB_PACKET`, and `DMA_PTE_PDE_PACKET`.

## Control Flow

DMA resume loops over engine 0 and engine 1. For each engine it chooses the ring, register offset, and writeback offset; clears semaphore timers; configures ring size and endian swapping; resets pointers; configures writeback address, ring base, IB control, and interrupt bits; enables the ring; marks it ready; and runs `radeon_ring_test()`. If either ring test fails, that ring is marked not ready and the error is returned.

IB execution optionally writes a next-rptr value to GPU memory for writeback users, pads until the DMA ring reaches the hardware-required alignment, and writes the indirect-buffer packet with the VMID and IB address/length.

VM page updates chunk work to fit packet limits. Copy mode copies PTE data from source memory, write mode writes explicit PTE values and optionally maps system pages through GART, and set mode emits a compact PTE/PDE packet for physically contiguous pages. Flush mode writes the page-directory base, flushes HDP, invalidates the VM context, and polls for invalidation completion.

## Dependencies

The file includes `radeon.h`, `radeon_asic.h`, `radeon_trace.h`, `ni.h`, and `nid.h`. It depends on Radeon ring helpers, writeback memory, VM/GART mapping helpers, reset-mask constants, DMA register definitions, and packet macros.

## Integration Points

- Called from `cayman_startup()`, `cayman_suspend()`, and `cayman_fini()` in `ni.c` for lifecycle management.
- Uses `cayman_gpu_check_soft_reset()` from `ni.c` via `ni.h`.
- Supplies DMA ring callbacks used by Radeon ASIC dispatch for pointer management, IB execution, lockup detection, and VM page table operations.
- Coordinates active VRAM size with TTM when the copy ring is one of the DMA rings.

## Risks

- Hardware requires DMA IB packets to end on an 8-DW boundary; incorrect padding can corrupt command parsing.
- Packet length limits force chunking; off-by-one errors in `ndw`, `count`, or address increments would write incorrect PTEs.
- System-memory PTE updates depend on `radeon_vm_map_gart()` when `R600_PTE_SYSTEM` is set.
- Engine selection is based on ring index; an unexpected ring index falls into DMA1 paths in several helpers.
- Resume enables rings only after register setup and ring tests; partial failures leave one engine unavailable.

## Test/Build Signals

- Compile signals validate DMA register/packet macros and callback signatures.
- `radeon_ring_test()` during `cayman_dma_resume()` is the primary runtime startup signal.
- VM correctness is signaled by successful page-table updates followed by VM flush completion and absence of VM faults.
- Lockup checks should update ring lockup state when reset-mask bits are absent and report lockups only when DMA reset bits remain set.
