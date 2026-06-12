# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vdi.c

## Purpose
`wave5-vdi.c` implements low-level Wave5 device interface functions for common-memory allocation, register access, coherent DMA buffer management, ring/work buffer writes, and SRAM pool allocation.

## Important APIs/data structures
Public functions include `wave5_vdi_init()`, `wave5_vdi_release()`, `wave5_vdi_write_register()`, `wave5_vdi_read_register()`, `wave5_vdi_clear_memory()`, `wave5_vdi_write_memory()`, `wave5_vdi_allocate_dma_memory()`, `wave5_vdi_free_dma_memory()`, `wave5_vdi_allocate_array()`, `wave5_vdi_allocate_sram()`, and `wave5_vdi_free_sram()`. The central buffer type is `struct vpu_buf`, with size, DMA address, and virtual address fields.

## Control flow
Initialization allocates common coherent memory sized by product code, verifies the product is a supported W-series device, and clears part of the VCPU register area if the firmware PC is zero. Register accessors perform direct `readl()`/`writel()` against `vdb_register + addr`. DMA helpers allocate, clear, write, free, or resize coherent buffers. Array allocation ensures a fixed count of buffers of a requested size and frees unused entries up to `MAX_REG_FRAME`. SRAM allocation uses a generic DMA pool when present and records the resulting `vpu_buf`.

## Dependencies
The file depends on `wave5-vdi.h`, `wave5-vpu.h`, `wave5-regdefine.h`, Linux DMA coherent allocation, generic allocator pools, and MMIO accessors. It gets `struct vpu_device` through `dev_get_drvdata()`.

## Integration points
`wave5-hw.c` uses these routines for firmware/common/work/task/framebuffer auxiliary memory and register programming. Decoder and encoder paths indirectly depend on VDI for bitstream buffers, compressed framebuffer auxiliaries, and SRAM. The `vpu_read_reg`/`vpu_write_reg` macros in `wave5-vdi.h` bind higher-level code to these accessors.

## Risks
`wave5_vdi_free_dma_memory()` returns `-EINVAL` when size is zero but still zeroes valid mapped buffers after freeing, so callers should not treat zero-size frees as fatal cleanup failures. `wave5_vdi_write_memory()` checks offset and length against buffer size but uses pointer arithmetic on `void *`, relying on compiler behavior accepted in kernel code. SRAM allocation silently returns if no pool exists, so later code must handle zero-sized SRAM. Product-code validation happens after common memory allocation and frees it on unsupported hardware.

## Test/build signals
Build signals include successful linkage with hardware backend calls. Runtime signals include common memory allocation logs, no unsupported-product warnings, successful firmware writes, register reads changing as expected, no DMA allocation failures, and clean free paths during device removal or instance cleanup.
