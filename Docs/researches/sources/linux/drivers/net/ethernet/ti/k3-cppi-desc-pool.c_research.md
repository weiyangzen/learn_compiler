# Research: sources/linux/drivers/net/ethernet/ti/k3-cppi-desc-pool.c

## Purpose
`k3-cppi-desc-pool.c` implements a reusable coherent-memory descriptor pool for TI K3 CPPI5 descriptors. It allocates a contiguous DMA-coherent block, divides it into fixed-size descriptors through `gen_pool`, translates between CPU and DMA addresses, and stores optional per-descriptor software metadata.

## Important APIs/Data Structures
- Private `struct k3_cppi_desc_pool` stores device, DMA base, CPU base, rounded descriptor size, total memory size, descriptor count, backing `gen_pool`, and `desc_infos`.
- `k3_cppi_desc_pool_create_name()` creates the pool and optional name.
- `k3_cppi_desc_pool_destroy()` frees coherent memory, metadata, gen_pool, and pool state, with a warning if descriptors are still allocated.
- `k3_cppi_desc_pool_virt2dma()` and `k3_cppi_desc_pool_dma2virt()` translate addresses by base-offset arithmetic.
- `k3_cppi_desc_pool_alloc()` and `k3_cppi_desc_pool_free()` allocate/free one descriptor-size chunk.
- Accessors report available descriptors, descriptor size, CPU base, and per-descriptor info slots.

## Control Flow
Creation allocates the pool object, rounds descriptor size to a power of two, computes memory size, duplicates the pool name, creates a gen_pool with the descriptor-size order, allocates the metadata array, allocates DMA-coherent memory, adds that memory to the gen_pool, and returns the pool. Failure paths unwind in reverse order. Allocation and free are thin wrappers around gen_pool. Destroy warns on leaked descriptors, frees coherent memory if present, frees descriptor info, destroys the gen_pool, and frees the pool object.

## Dependencies
Depends on Linux DMA coherent allocation, genalloc/gen_pool, device naming, kernel allocation helpers, and exported GPL symbols. The public declarations are in `k3-cppi-desc-pool.h`.

## Integration Points
Consumers in TI K3 networking or DMA drivers can create a descriptor pool and use DMA address translation when pushing descriptors to hardware rings. The per-descriptor info array gives users a side table for software context without embedding it in DMA descriptors.

## Risks
Address translation assumes the given CPU or DMA address belongs to the pool and does no bounds checking. `desc_idx` metadata access is unchecked. Rounding descriptor size up to a power of two changes memory use and alignment relative to caller input. Destroying with outstanding allocations only warns and still tears down resources. Pool size multiplied by rounded descriptor size can overflow `size_t` if abused by an invalid caller.

## Test/Build Signals
Build requires DMA mapping and genalloc support. Unit-style validation would create/destroy pools, allocate all descriptors, verify `avail`, round-trip CPU/DMA translations, set/get descriptor info, and trigger clean failure unwinding via fault injection. Runtime driver logs should not show the destroy leak warning.
