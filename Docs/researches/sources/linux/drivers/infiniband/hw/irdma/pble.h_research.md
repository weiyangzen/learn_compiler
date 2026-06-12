# Research: sources/linux/drivers/infiniband/hw/irdma/pble.h

## Purpose
`pble.h` defines the PBLE resource-management data model used by `pble.c` and callers that need hardware page-list entries. It describes allocation levels, backing chunk metadata, level-1 and level-2 PBLE result structures, and the public PBLE allocation/free/init API.

## Important APIs/Data Structures
- `enum irdma_pble_level` distinguishes no allocation, level-1 PBLE, and level-2 PBLE.
- `enum irdma_alloc_type` tracks whether a chunk is direct SD contiguous backing or paged SD backing.
- `struct irdma_chunk` represents a PBLE backing chunk with DMA page list, bitmap, size, FPM address, allocation type, and owning device.
- `struct irdma_pble_alloc` returns either a level-1 `struct irdma_pble_info` or level-2 root/leaf `struct irdma_pble_level2`.
- `struct irdma_hmc_pble_rsrc` is the top-level allocator state with FPM cursors, locks, PRM data, and statistics.

## Control Flow
The header has no executable flow but encodes the allocation contract: callers initialize PBLE resources with `irdma_hmc_init_pble()`, request PBLE ranges with `irdma_get_pble()`, inspect returned level/index/address/count fields, and return them with `irdma_free_pble()`. Lower-level PRM bitmap helpers manage chunk suballocation.

## Dependencies
The types reference `struct irdma_hmc_sd_entry`, `struct irdma_hmc_info`, `struct irdma_sc_dev`, `struct irdma_hw`, `struct irdma_dma_info`, and `struct irdma_virt_mem` from HMC/OS/shared headers. List, spinlock, and mutex types come from Linux headers included by translation units.

## Integration Points
`pble.c` implements the declared API. `hw.c` uses PBLE resources for control setup and virtual AEQ memory. HMC code supplies SD/PD backing and CQP programming for PBLE chunks.

## Risks
The constants assume 8-byte PBLEs (`PBLE_SHIFT`) and 512 PBLEs per 4 KiB page; changing them changes allocation math and FPM indexes. The `struct irdma_pble_alloc` union requires callers to interpret fields according to `level`. Lock comments identify separate mutex and spinlock protection domains.

## Test/Build Signals
Build signals include missing type definitions and prototype mismatches. Runtime validation includes PBLE initialization, level-1/level-2 allocation/free, virtual AEQ setup, and teardown through `irdma_destroy_pble_prm()`.
