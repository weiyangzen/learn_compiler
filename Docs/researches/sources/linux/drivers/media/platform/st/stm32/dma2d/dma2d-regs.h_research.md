# Research: sources/linux/drivers/media/platform/st/stm32/dma2d/dma2d-regs.h

## Purpose
This header defines STM32 DMA2D register offsets, bit masks, operation-mode bits, hardware limits, default frame sizes, and selected hardware color-mode values. It is the register contract used by the DMA2D low-level MMIO helpers and V4L2 frontend.

## Important APIs and Data Structures
- Register offsets cover control/status/interrupt clear, foreground/background memory and offset registers, pixel format/color registers, output registers, and number-of-line registers.
- Control bits include `CR_M2M`, `CR_M2M_PFC`, `CR_M2M_BLEND`, `CR_R2M`, interrupt enables, abort/suspend/start, and `CR_MODE_MASK`/`CR_MODE_SHIFT`.
- Interrupt flags include configuration, CLUT, watermark, transfer complete, and transfer error bits in ISR/IFCR form.
- Format-related masks cover foreground/background/output pixel format fields and ARGB color channels.
- Hardware/default constants include `MAX_WIDTH`, `MAX_HEIGHT`, `DEFAULT_WIDTH`, `DEFAULT_HEIGHT`, `DEFAULT_SIZE`, and color-mode boundary values.

## Control Flow
The constants are consumed when the frontend validates dimensions and when `dma2d-hw.c` programs a transfer. Operation modes from `enum dma2d_op_mode` are shifted into `CR_MODE_MASK`; dimensions are packed into `DMA2D_NLR_REG`; and interrupt/status masks are used by the ISR path.

## Dependencies
This header depends on kernel bit macros such as `BIT()` and `GENMASK()` being visible through including C files. It does not include those headers itself, so consumers must already include the normal kernel headers providing them.

## Integration Points
`dma2d-hw.c` uses nearly all register definitions. `dma2d.c` uses limits and defaults to validate V4L2 formats and initialize default frames. The hardware color-mode values must stay aligned with `enum dma2d_cmode` values in `dma2d.h` and the `formats[]` mapping in `dma2d.c`.

## Risks
Any mismatch between enum values and hardware CM bits will produce wrong pixel interpretation. `DEFAULT_SIZE` is fixed for the default ARGB32 240x320 frame and must change if default format/dimensions change. Width/height limits are hardware-specific and frontend validation depends on them being accurate.

## Test and Build Signals
Build success validates macro availability and consumers. Runtime validation includes correct register writes in dynamic debug traces, successful maximum-size clamping at 2592x2592, proper transfer-complete interrupt recognition, and expected color output for ARGB/RGB formats.
