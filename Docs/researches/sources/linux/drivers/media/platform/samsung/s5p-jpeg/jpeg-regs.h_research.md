# Research: sources/linux/drivers/media/platform/samsung/s5p-jpeg/jpeg-regs.h

## Purpose
`jpeg-regs.h` is a register map and bitfield catalog for the Samsung S5P/Exynos JPEG codec block. It does not implement behavior; it gives the JPEG driver symbolic offsets, masks, shifts, table bases, color-format selectors, interrupt bits, timer bits, DMA address registers, scaling controls, and RGB/YUV coefficient constants across S5PC210, Exynos4x12, and Exynos3250-style register layouts.

## Important APIs/Data Structures
The public API is entirely macro based. Important groups include `S5P_JPG*` legacy offsets, `EXYNOS4_*` codec-control, image-format, table-selection, and Huffman/quantizer table macros, and `EXYNOS3250_*` mode, DMA plane, stride, offset, output-format, stream-bound, scaling, interrupt, and coefficient macros. Parameterized helpers such as `S5P_QT_NUMt_SHIFT(t)`, `EXYNOS4_X_SIZE(x)`, `EXYNOS4_Q_TBL_COMP(c, n)`, and `EXYNOS3250_JPG_COEF(n)` encode register fields from caller-provided table/component indices.

## Control Flow
There is no C control flow. Runtime control is supplied by JPEG driver code that includes this header, writes mode/format/address/timer/table registers, starts the engine through `S5P_JSTART` or `EXYNOS3250_JSTART`, and interprets interrupt/status registers after hardware completion.

## Dependencies
The header depends only on preprocessor inclusion by the Samsung JPEG driver and on the kernel's integer type/bit operation conventions. It assumes callers perform `readl`/`writel` or equivalent MMIO operations with these offsets against the correct hardware variant.

## Integration Points
It integrates with the s5p-jpeg platform driver, V4L2 JPEG encode/decode paths, DMA buffer programming, color-format negotiation, and hardware interrupt handling. Variant-specific driver code must select the correct macro family for the SoC register layout.

## Risks
The header has dense bit manipulation where a wrong shift or variant-family mix can silently program the wrong hardware field. The visible text contains a duplicated continuation line in the `EXYNOS4_HOR_SCALING(x)` macro, which would be a compile-time syntax hazard if present in the active source. Register naming is broad and global, so collisions or accidental use across hardware generations are plausible.

## Test/Build Signals
Build signals are primarily compiler preprocessing and driver compilation of the JPEG module. Runtime signals are successful JPEG encode/decode, correct output colors/subsampling, sane stream byte counts, expected completion/error interrupts, and no timeout from timer/status registers.
