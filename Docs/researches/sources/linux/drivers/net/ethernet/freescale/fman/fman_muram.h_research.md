# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_muram.h

## Purpose
This header declares the FMan MURAM allocator interface. It lets FMan core code initialize a MURAM partition, allocate/free internal-memory ranges, and translate offsets to mapped addresses.

## Important APIs/Data Structures
The header defines `FM_MURAM_INVALID_ALLOCATION` and forward-declares opaque `struct muram_info`. It declares `fman_muram_init()`, `fman_muram_offset_to_vbase()`, `fman_muram_alloc()`, and `fman_muram_free_mem()`.

## Control Flow
The header has no runtime control flow. The expected sequence is initialize once from a physical base and size, allocate offsets for hardware resources, translate offsets when CPU access is needed, and free ranges with the same size used at allocation.

## Dependencies
It includes `<linux/types.h>` for `phys_addr_t` and `size_t`. The implementation supplies IO mapping and gen_pool behavior; callers only see the opaque handle and offsets.

## Integration Points
`fman.c` includes this header to create the MURAM allocator and reserve shared FIFO memory. Any future FMan submodule needing internal memory should use this interface rather than mapping MURAM independently.

## Risks
The API does not expose a destructor or ownership annotations for allocated ranges. Allocation failure is represented by an unsigned long error value, so callers must use the same error-value convention as the implementation. The invalid-allocation macro is `-1`, while the current implementation returns `-ENOMEM`, making generic `IS_ERR_VALUE()` checks safer than exact comparisons.

## Test/Build Signals
Build signals are correct linkage to `fman_muram.c` and valid type declarations. Runtime signals include successful MURAM initialization, valid non-error offsets, correct offset-to-vbase conversion, and stable operation when FMan allocates its FIFO region.
