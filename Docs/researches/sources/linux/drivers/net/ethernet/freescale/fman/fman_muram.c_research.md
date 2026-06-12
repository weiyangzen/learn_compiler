# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_muram.c

## Purpose
This file implements a small allocator wrapper for FMan MURAM, the internal memory region used by FMan blocks such as BMI FIFO/CAM resources. It maps the physical MURAM range, creates a gen_pool allocator, zeroes the region, and converts between allocated virtual addresses and offsets.

## Important APIs/Data Structures
Public APIs are `fman_muram_init()`, `fman_muram_offset_to_vbase()`, `fman_muram_alloc()`, and `fman_muram_free_mem()`. The private `struct muram_info` stores the `gen_pool`, mapped virtual base, and physical base. `fman_muram_vbase_to_offset()` converts a virtual allocation into an offset relative to the MURAM base.

## Control Flow
`fman_muram_init()` allocates metadata, creates a 64-byte-granularity gen_pool, ioremaps the physical range, adds it to the pool, clears the mapped memory with `memset_io()`, and returns the MURAM handle. `fman_muram_alloc()` obtains a virtual address from the pool, zeroes the allocation, and returns an offset. `fman_muram_free_mem()` converts an offset back to a virtual address and frees the range.

## Dependencies
The file depends on Linux `genalloc`, IO mapping helpers, slab allocation, and typed physical addresses. It is used by `fman.c` during core configuration and initialization.

## Integration Points
`fman_config()` creates the MURAM handle from the device-tree MURAM resource. `fman_init()` allocates common FIFO space from MURAM and stores the returned offset in FMan configuration. Other FMan blocks can use offsets with `fman_muram_offset_to_vbase()` when they need mapped access to allocated internal memory.

## Risks
There is no public destroy function in this file, so mapped MURAM and gen_pool lifetime are tied to the FMan instance. `fman_muram_alloc()` returns unsigned long offsets but uses `-ENOMEM` as an error value, so callers must use `IS_ERR_VALUE()` rather than compare against zero. Offset arithmetic assumes the allocation belongs to the same mapped MURAM base.

## Test/Build Signals
Build signals include `gen_pool_add_virt()` API compatibility and correct `phys_addr_t` typing. Runtime signals include successful ioremap and pool creation, zeroed MURAM contents, non-error offsets for required FMan FIFO allocations, and no invalid frees during teardown/error paths.
