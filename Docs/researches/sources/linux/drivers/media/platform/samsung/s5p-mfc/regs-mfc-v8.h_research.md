# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v8.h

## Purpose
`regs-mfc-v8.h` extends the v7/v6 MFC interface for v8 hardware. It introduces a more plane-oriented decoder buffer layout, updated display/decoded-frame registers, v8 encoder control offsets, minimum scratch-buffer registers, revised context sizes, buffer formulas, and alignment constants.

## Important APIs/Data Structures
Important macros include `S5P_FIMV_D_FIRST/SECOND/THIRD_PLANE_*_V8`, `S5P_FIMV_D_MV_BUFFER_*_V8`, v8 CPB/scratch/status/display/decoded registers, encoder rate-control and aspect/H.264 option registers, `MFC_*_CTX_BUF_SIZE_V8`, `S5P_FIMV_TMV_BUFFER_SIZE_V8`, `S5P_FIMV_SCRATCH_BUF_SIZE_*_V8`, `S5P_FIMV_ME_BUFFER_SIZE_V8`, `S5P_FIMV_D_ALIGN_PLANE_SIZE_V8`, `MAX_FW_SIZE_V8`, `MAX_CPB_SIZE_V8`, and `MFC_VERSION_V8`.

## Control Flow
There is no local flow. Runtime code switches to the v8 variant and v6-plus command protocol, while operation code selects these offsets when `IS_MFCV8_PLUS(dev)` is true.

## Dependencies
The header includes `<linux/sizes.h>` and `regs-mfc-v7.h`, inheriting all earlier v6/v7 definitions and helpers.

## Integration Points
It integrates with `mfc_drvdata_v8` and `mfc_drvdata_v8_5433` in `s5p_mfc.c`, decode default format selection in `s5p_mfc_dec_init()` where v8-plus defaults to `V4L2_PIX_FMT_NV12M`, and wakeup handling in `s5p_mfc_ctrl.c` where v8-plus waits for firmware status before issuing wakeup.

## Risks
v8 changes the decoder buffer model from luma/chroma naming toward first/second/third-plane naming; mixing v6/v7 offsets with v8 layout can misprogram multi-plane buffers. Buffer-size formulas directly protect DMA allocation safety. The header has a minor comment typo ("BUffer") but no behavior impact.

## Test/Build Signals
Signals include successful compilation of v8 variants, firmware `s5p-mfc-v8.fw` load, correct `NV12M` default capture format, successful wakeup from suspend, correct display/decode frame addresses, and no init-buffer underruns for multi-plane decode.
