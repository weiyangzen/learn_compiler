# Research: sources/linux/drivers/media/platform/st/sti/bdisp/bdisp-hw.c

## Purpose
This file programs the ST BDISP 2D blitter hardware for V4L2 memory-to-memory operations. It owns reset/IRQ register handling, DMA allocation for node lists and filter tables, fixed-point scale increment calculation, and conversion of a `bdisp_ctx` request into one or more `struct bdisp_node` descriptors consumed by the accelerator.

## Important APIs/data structures
The exported entry points are `bdisp_hw_reset`, `bdisp_hw_get_and_clear_irq`, `bdisp_hw_alloc_nodes`, `bdisp_hw_free_nodes`, `bdisp_hw_alloc_filters`, `bdisp_hw_free_filters`, and `bdisp_hw_update`. Internal `struct bdisp_op_cfg` captures derived operation flags such as scaling, flipping, wide-source splitting, colorspace conversion, plane count, and chroma subsampling. `struct bdisp_filter_addr` binds scaling filter ranges to DMA-visible coefficient tables.

## Control flow
Probe/open paths allocate nodes and filters before jobs run. `bdisp_hw_update` saves the current request for debug, builds all nodes, writes node pointers to BDISP registers, and starts the AQ queue. Node construction derives increments from source/destination crop sizes, chooses register color encodings, sets source/target addresses, enables scaling/filter/color-conversion bits, handles RGB/Y/CbCr targets, and splits wide or multiplanar work into multiple descriptors. IRQ handling reads interrupt status, clears queue interrupts, and reports completion to the V4L2 side.

## Dependencies
The file depends on `bdisp.h` for context/frame/request ownership, `bdisp-reg.h` for descriptor and register bit definitions, and `bdisp-filter.h` for coefficient table shapes. It uses kernel DMA allocation, MMIO read/write helpers, polling delays, and V4L2 pixel format constants reachable through the public BDISP structures.

## Integration points
`bdisp-v4l2.c` calls this file from device probe, context open/release, mem2mem job submission, timeout recovery, and IRQ completion paths. Debug support consumes the saved request and node copies stored through `bdisp_hw_save_request`.

## Risks
The most fragile areas are fixed-point scaling bounds, physical address arithmetic for multi-plane and wide-node splits, and format-specific register bit composition. A bad descriptor can hang hardware or corrupt DMA output. Filter DMA allocation must remain coherent with the register-programmed physical addresses, and reset polling must match real hardware timing.

## Test/build signals
Build coverage comes through the BDISP driver object that links this file with the V4L2 frontend. Runtime signals include successful reset, allocated node/filter DMA buffers, AQ interrupt arrival, no timeout work firing, and correct image transform output for scaling, flips, RGB/YUV conversion, NV12 chroma planes, and source widths above `MAX_SRC_WIDTH`.
