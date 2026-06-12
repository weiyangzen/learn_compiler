# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vdi.h

## Purpose
`wave5-vdi.h` declares the low-level Wave5 device interface for register access and buffer descriptors.

## Important APIs/data structures
It defines `VPU_PRODUCT_CODE_REGISTER` at `0x1044`, `vpu_write_reg()` and `vpu_read_reg()` macros that delegate to VDI register accessors, and `struct vpu_buf` with `size`, DMA address `daddr`, and CPU virtual address `vaddr`. It declares `wave5_vdi_init()` and `wave5_vdi_release()`.

## Control flow
The header does not implement logic, but it establishes the flow used by the hardware backend: initialize VDI/common memory, read product information, use `vpu_read_reg` and `vpu_write_reg` for MMIO programming, and release common resources during shutdown.

## Dependencies
It includes `wave5-vpuconfig.h` and Linux string, slab, and device headers. It relies on implementation functions in `wave5-vdi.c`, including register accessors that are not prototyped in this header but are invoked through macros.

## Integration points
`wave5-hw.c` and other Wave5 files use `struct vpu_buf` to pass coherent memory descriptors across VDI, hardware, decoder, and encoder layers. The register macros are the local convention for programming offsets from `wave5-regdefine.h`.

## Risks
The header exposes only a minimal subset of VDI declarations despite macros naming `wave5_vdi_write_register()` and `wave5_vdi_read_register()`. If compiler warning settings change, missing prototypes could become visible depending on included declarations elsewhere. The comments use C++-style line comments, consistent with current kernel tolerance but not the dominant local style.

## Test/build signals
Successful builds of files using `vpu_read_reg`, `vpu_write_reg`, and `struct vpu_buf` verify the header contract. Runtime signals come from VDI initialization and release in the implementation file.
