# Research: sources/linux/drivers/media/platform/samsung/exynos-gsc/gsc-regs.h

## Purpose
This header defines the Exynos G-Scaler register map and bitfield helpers used by the GSC hardware access layer. It is a low-level hardware contract rather than an algorithmic implementation.

## Important APIs/data structures
The important definitions are offsets such as `GSC_ENABLE`, `GSC_SW_RESET`, `GSC_IRQ`, `GSC_IN_CON`, `GSC_SRCIMG_SIZE`, `GSC_OUT_CON`, scaler ratio registers, destination image registers, and input/output base-address and mask registers. It also defines bitfield helper macros for sizes, offsets, scaler ratios, rotation modes, RGB/YUV format selectors, chroma order, tile mode, global alpha, and path selection.

## Control flow
There is no executable control flow in this header. The expected programming sequence is implied by the register groups: reset/control, IRQ setup, input path/format/geometry, output path/format/geometry, scaler ratios, DMA base addresses, and final `GSC_ENABLE_SFR_UPDATE`.

## Dependencies
The header has no external include dependency beyond standard preprocessor use. It is consumed by `gsc-regs.c` through `gsc-core.h` and by any other GSC code that performs direct register programming.

## Integration points
`gsc-regs.c` uses these macros for all MMIO offsets and bit encodings. Higher-level code should not need raw literal offsets if it routes hardware access through the register helper layer.

## Risks
The definitions are tightly coupled to a specific G-Scaler IP revision. A wrong offset or bit encoding causes silent hardware misconfiguration. The macros do not mask input values, so callers must supply values already within hardware field widths. Similar input/output format macros and misspelled names like `OEDER` increase maintenance risk.

## Test/build signals
Build signals are successful compilation of GSC register users. Hardware validation requires reset, IRQ, DMA address, format, scaler, rotation, tiling, and alpha tests across representative formats because this header itself cannot be unit-tested meaningfully.
