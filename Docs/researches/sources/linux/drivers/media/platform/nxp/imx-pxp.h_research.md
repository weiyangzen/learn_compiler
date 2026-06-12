# Research: sources/linux/drivers/media/platform/nxp/imx-pxp.h

## Purpose

`imx-pxp.h` is the register-definition header for the Freescale/NXP PXP hardware block. It provides register offsets, set/clear/toggle aliases, bit masks, bit positions, field constructors, and enumerated field values consumed by `imx-pxp.c` when programming scaling, rotation, CSC, output, interrupts, and data-path muxing.

## Important APIs/Data Structures

- The file does not define C functions or structs; its API is preprocessor constants.
- `HW_PXP_*` macros name register offsets, including `CTRL`, `STAT`, output buffer registers, processed surface registers, CSC coefficient registers, LUT/data-path registers, IRQ registers, `NEXT`, debug registers, and `VERSION`.
- `BM_PXP_*` macros define bit masks, `BP_PXP_*` macros define bit positions, and `BF_PXP_*()` macros construct field values.
- `BV_PXP_*` constants enumerate hardware field values, such as pixel formats, rotation modes, block sizes, data-path mux selections, CSC modes, and debug selectors.
- Set/clear/toggle register offsets mirror the hardware convention used by `pxp_write()` in the driver.

## Control Flow

There is no executable control flow in this header. Control flow appears indirectly through the driver:

- `pxp_soft_reset()` toggles `BM_PXP_CTRL_SFTRST` and waits for `BM_PXP_CTRL_CLKGATE`.
- `pxp_start()` uses output, processed-surface, CSC, LUT, data-path, IRQ, and enable macros to construct a full hardware transaction.
- `pxp_irq_handler()` checks `BM_PXP_STAT_IRQ0`, clears status through `HW_PXP_STAT_CLR`, and reads/clears the auxiliary IRQ register on unexpected interrupt causes.
- Format conversion helpers map V4L2 fourcc values to the `BV_PXP_PS_CTRL_FORMAT__*` and `BV_PXP_OUT_CTRL_FORMAT__*` values defined here.

## Dependencies

- The header depends only on C preprocessing and integer expressions.
- It is included by `imx-pxp.c`, which supplies Linux types and uses the macros in regmap writes.
- Macro naming and content are derived from Freescale/NXP register descriptions, as noted by the file comment.

## Integration Points

- Serves as the hardware contract between the V4L2 PXP driver and the MMIO register block.
- Data-path mux macros are used by the SoC-specific callbacks in `imx-pxp.c`.
- CSC coefficient field macros are used to encode matrix coefficients and offsets for YUV/RGB conversion.
- Version field masks support probe-time hardware version logging.

## Risks

- Generated-style macros are repetitive; a single incorrect mask, shift, or enum value can silently misprogram hardware.
- Field constructors do not validate ranges; callers must provide values that fit the target bitfield.
- Some reserved-field macros exist alongside active fields, increasing the chance of accidental writes if a caller uses the wrong constant.
- Register definitions are tightly coupled to PXP hardware revisions; adding a new SoC may need audit of data-path mux and format values.

## Test/Build Signals

- A compile build of `imx-pxp.c` is the primary syntactic validation for macro names used by the driver.
- Runtime probe reading `HW_PXP_VERSION` and successfully completing `pxp_soft_reset()` validates core offsets enough for basic device discovery.
- Format conversion, CSC, interrupt, and reset tests are needed to validate the semantic correctness of the bit definitions.
