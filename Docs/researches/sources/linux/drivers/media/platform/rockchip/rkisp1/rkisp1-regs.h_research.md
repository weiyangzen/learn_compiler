# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-regs.h

## Purpose

`rkisp1-regs.h` is the hardware register contract for the Rockchip ISP1 driver. It defines register offsets, bit masks, field packing helpers, reserved-bit masks, interrupt bits, module controls, and version-specific layouts used by the ISP, memory interface, resizers, MIPI input, statistics engines, image effects, BLS, LSC, DPF, DPCC, WDR, companding, and related blocks.

The file contains no executable code. Its purpose is to make register programming in driver C files readable and consistent.

## Important APIs/Data Structures

- ISP control and acquisition macros: `RKISP1_CIF_ISP_CTRL_*`, `RKISP1_CIF_ISP_ACQ_PROP_*`, and ISP interrupt bits such as `RKISP1_CIF_ISP_FRAME`, `RKISP1_CIF_ISP_AWB_DONE`, `RKISP1_CIF_ISP_EXP_END`, and `RKISP1_CIF_ISP_HIST_MEASURE_RDY`.
- Memory interface definitions: `RKISP1_CIF_MI_CTRL_*`, stream-specific interrupt helpers such as `RKISP1_CIF_MI_FRAME(stream)`, and DMA format/start registers.
- Resizer and dual-crop macros: `RKISP1_CIF_RSZ_*`, `RKISP1_CIF_DUAL_CROP_*`, `RKISP1_CIF_MRSZ_BASE`, and `RKISP1_CIF_SRSZ_BASE`.
- 3A measurement definitions: AWB, AE, AFM, histogram, and BLS register offsets and field extraction helpers.
- ISP processing block definitions: LSC, FLT, CTK, GOC, DPCC, DPF, companding, WDR, image effects, color processor, flash, shutter, and demosaic controls.
- Version-specific definitions are explicit: many macros end in `_V10` or `_V12`, especially for AWB, AE, histogram, gamma out, and LSC packing.
- Address layout macros define base offsets for major blocks, then derive concrete register addresses by adding fixed offsets or index-based functions.

## Control Flow

There is no runtime control flow. Driver code includes this header and uses the macros while programming hardware. The implicit flow is:

- choose a hardware block;
- select the correct v10 or v12 register layout where applicable;
- mask or pack values with the defined helpers;
- pass the resulting register offset and value to `rkisp1_read()` or `rkisp1_write()`.

Because the header encodes both addresses and bit semantics, errors here propagate into every call site that controls hardware.

## Dependencies

- Assumes kernel bit helpers such as `BIT()` and `GENMASK()` are available through including translation units or common headers.
- Used by the RKISP1 C implementation files through `rkisp1-common.h` and direct or indirect inclusion.
- Its symbols are consumed by the params, stats, resizer, capture, ISP, CSI, common, and debug paths of the RKISP1 driver.

## Integration Points

- `rkisp1-params.c` uses processing and measurement register macros to configure ISP modules from metadata buffers.
- `rkisp1-stats.c` uses interrupt and field-extraction macros to read AWB, AEC, AFM, histogram, and BLS results.
- `rkisp1-resizer.c` uses resizer and dual-crop register macros to set scaling ratios, LUTs, crop rectangles, and shadow-update bits.
- Capture and memory-interface code depend on MI register definitions for stream routing, DMA layout, frame completion, and status handling.
- CSI/MIPI paths depend on MIPI control and error macros for lane configuration and error reporting.

## Risks

- Register offsets are hardware ABI. A single incorrect offset or field shift can silently program the wrong hardware block.
- Version-specific macros are easy to mix. V10 and V12 histogram, AWB, AE, gamma, and LSC layouts differ while serving similar driver logic.
- Some macros preserve or isolate reserved bits. Callers that ignore these masks can write undefined fields and cause hardware-specific failures.
- Several helper macros perform packing, extraction, or masking with fixed widths. Changing user-visible structure widths without matching register masks can truncate values.
- Stream-specific interrupt macros assume valid stream IDs and object layout at call sites.

## Test/Build Signals

- Compile success confirms macro names and syntactic definitions are visible to all users, but it does not prove offsets are correct.
- Strong runtime signals are frame interrupts, correct MI frame completion, stable resizer output dimensions, and successful 3A statistics collection.
- Hardware register dumps or debug traces can verify that params and resizer code write expected offsets with expected packed values.
- Regression tests should exercise both v10 and v12 ISP versions, because many register definitions deliberately diverge by version.
