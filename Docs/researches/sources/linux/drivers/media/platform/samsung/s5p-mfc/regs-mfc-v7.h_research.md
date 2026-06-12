# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v7.h

## Purpose
`regs-mfc-v7.h` extends the v6 MFC register model for v7 hardware. It adds VP8 encode support, v7 source/encoded-source plane registers, VP8 encoder option registers, padding sizes, context sizes, and v7-specific scratch-buffer formulas.

## Important APIs/Data Structures
Key macros are `S5P_FIMV_CODEC_VP8_ENC_V7`, `S5P_FIMV_E_SOURCE_*_V7`, `S5P_FIMV_E_ENCODED_SOURCE_*_V7`, `S5P_FIMV_E_VP8_*_V7`, `MAX_FW_SIZE_V7`, `MAX_CPB_SIZE_V7`, `MFC_VERSION_V7`, `MFC_NUM_PORTS_V7`, `MFC_LUMA_PAD_BYTES_V7`, `MFC_CHROMA_PAD_BYTES_V7`, `MFC_*_CTX_BUF_SIZE_V7`, and v7 scratch buffer sizing macros.

## Control Flow
The header has no code flow. Runtime code selects the v7 variant and then uses inherited v6 command flow with these extra v7 definitions available for operation code.

## Dependencies
It includes `regs-mfc-v6.h`, inheriting v6 register definitions, codec IDs, command constants, and alignment helpers.

## Integration Points
The visible integration point is `mfc_drvdata_v7` and `mfc_drvdata_v7_3250` in `s5p_mfc.c`, which use v7 sizes, firmware name, version bit, port count, and clock names. Encoder operation code can use the VP8-specific registers when VP8 encode is active.

## Risks
The v7 header is small but changes padding and scratch sizing, which affects DMA buffer layout. The `s5p_mfc_cmd_v6.c` codec switch maps `S5P_MFC_CODEC_VP8_ENC` to `S5P_FIMV_CODEC_VP8_ENC_V7` regardless of exact v6-plus generation, so operation code must ensure the codec is exposed only on capable variants.

## Test/Build Signals
Build signals are availability of v7 macros to shared v6-plus code. Runtime signals are successful probe/open with `s5p-mfc-v7.fw`, correct v7 format/codec enumeration, VP8 encode command acceptance on v7-capable hardware, and stable buffer sizing during init-buffer and frame-start commands.
