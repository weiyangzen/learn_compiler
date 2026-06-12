# Research: sources/linux/arch/sh/include/asm/dma.h

## Purpose
Defines SH DMA metadata, register access helpers, and channel/controller declarations consumed by the DMA engine implementation.

## Important APIs/Data Structures
- Primary callable routines include `get_dma_residue`, `get_dma_info`, `get_dma_channel`, `dma_wait_for_completion`, `dma_configure_channel`, `register_dmac`, `unregister_dmac`, `dma_create_sysfs_files`, ....
- Key data structures or typed layouts include `struct dma_ops`, `struct dma_channel`, `struct dma_info`, `struct dma_chan_caps`, `enum (anonymous)`.
- Important macros and constants include `__ASM_SH_DMA_H`, `DMA_MODE_READ`, `DMA_MODE_WRITE`, `DMA_MODE_MASK`, `DMA_AUTOINIT`, `to_dma_channel(channel)`, `dma_write(chan, from, to, size)`, `dma_write_page(chan, from, to)`, ....
- Direct include dependencies visible in the file are `<linux/spinlock.h>`, `<linux/wait.h>`, `<linux/sched.h>`, `<linux/device.h>`, `<asm-generic/dma.h>`.

## Control Flow
- The file's executable flow is concentrated in `get_dma_residue`, `get_dma_info`, `get_dma_channel`, `dma_wait_for_completion`, `dma_configure_channel`, `register_dmac`, ..., which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/spinlock.h>`, `<linux/wait.h>`, `<linux/sched.h>`, `<linux/device.h>`, `<asm-generic/dma.h>`.
- Cross-file linkage is visible through extern declarations like `dma_xfer`, `get_dma_residue`, `get_dma_info`, `get_dma_channel`, `dma_wait_for_completion`, `dma_configure_channel`, `register_dmac`, `unregister_dmac`, ....

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- DMA descriptor or register mistakes can corrupt memory, hang peripherals, or require device-specific timing to reproduce.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `get_dma_residue`, `get_dma_info`, `get_dma_channel`, `dma_wait_for_completion`, `dma_configure_channel`, `register_dmac`, ....
- File shape signal: this header is 133 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
