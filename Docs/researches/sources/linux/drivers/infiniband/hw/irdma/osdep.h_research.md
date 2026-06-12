# Research: sources/linux/drivers/infiniband/hw/irdma/osdep.h

## Purpose
`osdep.h` provides the operating-system dependency boundary for the shared IRDMA core. It defines simple DMA/virtual memory wrappers, forward declares shared device/QP/VSI objects, and declares OS-specific callback hooks for RDMA core conversion, PUDA/IEQ processing, CQP/HMC operations, termination timers, stats timers, MMIO access, and virtual memory page mapping.

## Important APIs/Data Structures
- `struct irdma_dma_info` stores a DMA address list for virtually mapped pages.
- `struct irdma_dma_mem` stores virtual address, DMA physical address, and size for coherent allocations.
- `struct irdma_virt_mem` stores virtual address and size for non-DMA allocations.
- Declared hooks include `to_ibdev()`, `irdma_cqp_sds_cmd()`, `irdma_cqp_manage_hmc_fcn_cmd()`, `irdma_alloc_query_fpm_buf()`, `wr32()`, `rd32()`, `rd64()`, `irdma_map_vm_page_list()`, and `irdma_unmap_vm_page_list()`.

## Control Flow
The header has no executable control flow. It defines the callback surface that lower-level shared code can call without directly depending on each OS implementation file. For example, HMC code calls CQP SDS commands and MMIO writes through declarations reachable here, and PBLE/AEQ code uses virtual page mapping declarations.

## Dependencies
The header includes Linux PCI, bitfield, RDMA verbs, and DSCP headers. It depends on shared IRDMA enum and struct definitions being available in translation units that include it alongside `type.h`/`defs.h`.

## Integration Points
`hmc.c`, `pble.c`, `i40iw_hw.c`, `icrdma_hw.c`, and `ig3rdma_hw.c` include this header directly. `main.h` includes it before most common driver declarations. The structs defined here are embedded throughout HMC, PBLE, CQP, CCQ, CEQ, AEQ, and RF state.

## Risks
These packed memory structs are used for DMA and hardware-visible alignment-sensitive state; changing layout or size can break callers. The header declares many cross-layer callbacks, so prototype drift can create subtle integration failures across shared-core and OS-specific code.

## Test/Build Signals
Build signals include unresolved callback declarations, missing Linux headers, and type mismatches. Runtime signals include DMA allocation/free correctness, MMIO access correctness, virtual AEQ page mapping, HMC/CQP command success, and termination/stats timer behavior.
