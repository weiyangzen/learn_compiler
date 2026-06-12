# Research: sources/linux/drivers/media/platform/st/stm32/dma2d/dma2d-hw.c

## Purpose
This file provides the low-level register programming helpers for the STM32 DMA2D Chrom-Art Accelerator driver. It abstracts relaxed MMIO reads/writes and configures common job dimensions, output format/address, foreground input, background input, interrupt enables, and start/clear operations.

## Important APIs and Data Structures
- `dma2d_start()` sets `CR_START` in `DMA2D_CR_REG`.
- `dma2d_get_int()` reads `DMA2D_ISR_REG` and `dma2d_clear_int()` writes pending interrupt bits to `DMA2D_IFCR_REG`.
- `dma2d_config_common()` programs operation mode and line/pixel count in `DMA2D_CR_REG` and `DMA2D_NLR_REG`.
- `dma2d_config_out()` enables core interrupts, configures output color mode, memory address, output color register, and output line offset.
- `dma2d_config_fg()` and `dma2d_config_bg()` configure foreground/background memory addresses, line offsets, pixel formats, alpha modes, alpha values, and constant colors.
- All helpers consume `struct dma2d_dev` and `struct dma2d_frame` from `dma2d.h` plus register constants from `dma2d-regs.h`.

## Control Flow
The V4L2 mem2mem frontend prepares a job, resolves source/destination DMA addresses, and calls these helpers before starting hardware. Foreground is configured from the OUTPUT buffer, optional background setup exists for blend support, output is configured from the CAPTURE buffer, common mode/dimensions are programmed, and `dma2d_start()` launches the transfer. The IRQ handler later reads and clears interrupt status through this file.

## Dependencies
The file depends on Linux IO accessors (`readl_relaxed`, `writel_relaxed`) and local register/mode definitions. It assumes callers hold appropriate serialization because the helpers do not lock. It also assumes the DMA2D clock and MMIO region are enabled/mapped by the caller.

## Integration Points
`dma2d.c` calls these functions from `device_run()` and `dma2d_isr()`. `dma2d-regs.h` defines the register offsets and masks used here, while `dma2d.h` declares the public prototypes and frame/device structures.

## Risks
Bitfield programming must match hardware register layout. The alpha mode writes mask `(frm->a_mode << 16) & 0x03`, which may be suspicious because the mask is applied after shifting and can clear shifted bits; any alpha-mode change should be validated carefully. Output color mode is only programmed for hardware-supported color mode ranges, so unsupported formats must be filtered in the higher layer. These helpers perform no address, size, or alignment checks.

## Test and Build Signals
Compilation verifies prototypes and register constants. Runtime signals are successful DMA2D transfers, `ISR_TCIF` completion interrupts, expected output format conversion/fill behavior, and interrupt flags being cleared through `DMA2D_IFCR_REG` without repeated stale IRQs.
