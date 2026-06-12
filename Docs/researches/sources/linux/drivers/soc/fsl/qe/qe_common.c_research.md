# Research: sources/linux/drivers/soc/fsl/qe/qe_common.c

## Purpose
This file implements the shared CPM/QE MURAM allocator. It discovers multi-user RAM regions from device tree, maps the MURAM address space, exposes allocation/free helpers, and converts between MURAM offsets, virtual addresses, and DMA addresses.

## Important APIs/Data Structures
Static state includes `muram_pool`, `cpm_muram_lock`, `muram_vbase`, `muram_pbase`, and `muram_block_list`. `struct muram_block` tracks each allocation's start offset and size for freeing. Exported APIs include `cpm_muram_init()`, `cpm_muram_alloc()`, `cpm_muram_free()`, `devm_cpm_muram_alloc()`, `cpm_muram_alloc_fixed()`, `devm_cpm_muram_alloc_fixed()`, `cpm_muram_addr()`, `cpm_muram_offset()`, `cpm_muram_dma()`, and `cpm_muram_free_addr()`.

## Control Flow
`cpm_muram_init()` finds the modern `fsl,cpm-muram-data` node or legacy `data-only` node, creates a gen_pool, translates the base address, adds each resource range into the pool with a fixed offset bias, and maps the full MURAM span. Allocations take the spinlock, allocate a tracking entry, allocate from gen_pool using either aligned or fixed placement, zero the allocated MMIO region, track it on the list, and return a MURAM offset.

## Dependencies
The file depends on device tree address translation, genalloc, MMIO mapping, spinlocks, devres, and QE public definitions. It is compiled for both CPM and QUICC Engine paths.

## Integration Points
`qe.c` calls MURAM init during QE reset and uses `qe_muram_alloc()` aliases for SDMA buffers. Other CPM/QE protocol drivers allocate buffer descriptors and parameter RAM through these exported helpers.

## Risks
`cpm_muram_free()` frees `size` zero if the offset is not found, which avoids freeing real pool space but may mask double-free or invalid-free callers. The allocator uses `GFP_ATOMIC` for tracking entries under a spinlock. The pool offset bias avoids zero returns from genalloc, so all callers must consistently add/subtract `GENPOOL_OFFSET`.

## Test/Build Signals
Probe/init success requires a valid MURAM data node and successful gen_pool population. Tests should allocate/free aligned and fixed regions, verify zeroing, and validate address/DMA conversions. Build signals include successful compilation under both `CONFIG_QUICC_ENGINE` and `CONFIG_CPM`.
