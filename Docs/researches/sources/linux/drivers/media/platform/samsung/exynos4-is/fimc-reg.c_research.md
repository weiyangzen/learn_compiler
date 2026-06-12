# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-reg.c

## Purpose
This file is the low-level MMIO programming layer for Samsung FIMC hardware. It configures reset, input and output DMA, camera source routing, scaler setup, rotation/flip, image effects, alpha, capture enable/disable, interrupts, buffer addresses, and ISP writeback system registers.

## Important APIs/Data Structures
It exports helpers declared in `fimc-reg.h`, including `fimc_hw_reset()`, `fimc_hw_set_rotation()`, `fimc_hw_set_target_format()`, `fimc_hw_set_out_dma()`, `fimc_hw_set_prescaler()`, `fimc_hw_set_mainscaler()`, `fimc_hw_set_in_dma()`, `fimc_hw_set_input_path()`, `fimc_hw_set_output_path()`, `fimc_hw_set_input_addr()`, `fimc_hw_set_output_addr()`, camera source/type/polarity helpers, IRQ helpers, frame-index readers, and capture activation helpers.

## Control Flow
Higher-level code prepares a `struct fimc_ctx` and calls these helpers in a strict order: select paths, configure input DMA and source format, configure scaler ratios, set output format/DMA, set transform/effect controls, program addresses, then enable scaler/capture/input DMA. Camera capture paths additionally program bus type, polarity, source size, and crop offsets. Deactivation enables last IRQ, disables capture and scaler, then clears last IRQ control.

## Dependencies
It depends on `fimc-core.h` for context/frame/format metadata, `fimc-reg.h` for register constants, `media-dev.h` for system integration, Linux regmap for SYSREG writeback configuration, and V4L2 media-bus constants.

## Integration Points
`fimc-m2m.c` uses these helpers for mem2mem execution. Capture code elsewhere in the same driver family uses the camera source, offset, output address, frame-index, and capture activation APIs. ISP writeback configuration integrates with Exynos SYSREG through `fimc_hw_camblk_cfg_writeback()`.

## Risks
This layer assumes callers hold the appropriate device spinlock for register sequences. Bitfield programming is highly format- and variant-dependent; unsupported media-bus codes return errors in some paths but are no-ops in others. Rotation changes swap effective target dimensions and interact with input/output rotator limitations.

## Test/Build Signals
Compile tests catch register macro drift and variant-field usage. Hardware validation should compare register dumps across M2M scaling, camera capture, tiled and linear formats, rotations, writeback input, and interrupt/frame-index behavior.
