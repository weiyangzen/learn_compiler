# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/si_dma.c

## Purpose
`si_dma.c` implements the Southern Islands SDMA IP block. It initializes two DMA engines, exposes ring and buffer operations, emits DMA packets for IBs, fences, VM updates, copies/fills, and wires SDMA trap interrupts into the AMDGPU fence system.

## Important APIs/data structures
- Exports `si_dma_ip_block`, an `AMDGPU_IP_BLOCK_TYPE_SDMA` block with lifecycle callbacks.
- `sdma_offsets[SDMA_MAX_INSTANCE]` maps instance 0/1 to `DMA0_REGISTER_OFFSET` and `DMA1_REGISTER_OFFSET`.
- `si_dma_ring_funcs` defines SDMA ring behavior: pointers, IB/fence emission, VM flush, tests, padding, and register writes.
- `si_dma_vm_pte_funcs` provides DMA-assisted page table update callbacks.
- `si_dma_buffer_funcs` provides TTM buffer copy/fill packet emission.
- `si_dma_trap_irq_funcs` handles trap IRQ enable/disable and fence processing.

## Control flow
Early init sets `adev->sdma.num_instances` to two, installs ring/buffer/IRQ funcs, and registers VM PTE schedulers. Software init registers legacy IRQ IDs 224 and 244, then initializes `sdma0` and `sdma1` rings. Hardware init programs ring buffer registers, writeback read pointer addresses, IB controls, disables context-empty interrupts, enables each ring, and runs a ring test. Fence emission writes fence packets and emits a trap. Trap IRQ processing selects ring 0 or ring 1 based on source ID. Suspend/resume maps to hardware stop/start.

## Dependencies
The file depends on AMDGPU core ring, IB, IRQ, fence, writeback, and memory-management helpers; `sid.h` packet/register macros; `si.h` VM flush sizing; and OSS 1.0 register definitions. It uses Linux DMA fence waiting and AMDGPU trace infrastructure.

## Integration points
The ring functions are consumed by the generic scheduler and IB submission path. The buffer functions attach to `adev->mman` and are used for GPU memory moves/fills. VM PTE callbacks attach through `amdgpu_sdma_set_vm_pte_scheds`. Trap IRQs flow through AMDGPU IRQ dispatch and call `amdgpu_fence_process`.

## Risks
The SDMA packet format is tightly packed and SI only supports 8-bit high address fragments for several packet fields. IB packets must align to an 8-dword boundary. Ring frame sizes must match all emitted packets. Soft reset is explicitly not implemented, so recovery relies on higher-level full reset. IRQ source ID routing assumes legacy IDs 224 and 244 map to the two engines.

## Test/build signals
Compile coverage requires SI register macros and SDMA core APIs. Runtime signals include successful `amdgpu_ring_test_helper`, `si_dma_ring_test_ring` writing `0xDEADBEEF`, IB test fence completion, fence processing from trap IRQs, and no timeout from `si_dma_wait_for_idle`.
