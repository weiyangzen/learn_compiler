# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isp_param/src/isp_param.c

## Purpose
This file implements ISP parameter segment descriptor manipulation, memory allocation/freeing, firmware offset loading, host-to-DDR parameter copy, and pipeline enablement through DMEM parameter state.

## Important APIs/data structures
Setter/getter functions operate on host, CSS, and ISP segment matrices. `ia_css_isp_param_allocate_isp_parameters()` allocates host memory with `kvcalloc()` and non-PARAM CSS memory with `hmm_alloc()`. `ia_css_init_memory_interface()` creates the ISP-facing CSS segment view. `ia_css_isp_param_copy_isp_mem_if_to_ddr()` copies host blobs through `hmm_store()`.

## Control flow
Allocation initializes every class/memory slot from optional initializers, allocates only nonzero sizes, and jumps to cleanup on failure. Destroy iterates all slots and frees host/CSS memory. Firmware offset loading either clears or points each class at `fw + offset`. Enablement writes zero to the first DMEM PARAM word when present.

## Dependencies
It depends on HMM, kernel allocation helpers, ISP parameter type definitions, and `IA_CSS_ISP_DMEM0`/memory-count constants.

## Integration points
Pipeline/binary setup uses this to prepare parameter memory before ISP execution and to push config/state blobs to DDR-visible memory.

## Risks
There are limited bounds checks for class/memory indices in setters/getters. PARAM class CSS memory is intentionally not allocated, so callers must understand that only non-PARAM classes get DDR backing here. Size mismatch during copy returns `-EINVAL`.

## Test/build signals
Tests should cover zero-size descriptors, partial allocation failure cleanup, firmware offset initialization on/off, PARAM versus CONFIG/STATE allocation differences, and DDR copy mismatch handling.
