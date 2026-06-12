# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v10.h

## Purpose
`regs-mfc-v10.h` extends the v8/v7/v6 MFC register family for Samsung MFC v10 hardware. It adds v10-specific MMIO offsets, buffer sizing constants, codec IDs for HEVC/VP9, and motion-estimation scratch-size formulas.

## Important APIs/Data Structures
The important exports are `S5P_FIMV_MFC_CLOCK_OFF_V10`, `S5P_FIMV_MFC_STATE_V10`, static decoder buffer registers, HEVC and hierarchical encoder control registers, `MFC_*_V10` context/firmware/CPB sizes, `MFC_VERSION_V10`, `MFC_NUM_PORTS_V10`, `S5P_FIMV_CODEC_HEVC_DEC`, `S5P_FIMV_CODEC_VP9_DEC`, `S5P_FIMV_CODEC_HEVC_ENC`, `DEC_VP9_STATIC_BUFFER_SIZE`, and `ENC_V100_*_SIZE()` formulas.

## Control Flow
No executable control flow exists. The core driver selects an MFC v10 variant in `s5p_mfc.c`; operation code and command setup then use these macros while programming registers or allocating internal buffers.

## Dependencies
The header includes `<linux/sizes.h>` and `regs-mfc-v8.h`, inheriting older register definitions and alignment formulas. It assumes `DIV_ROUND_UP` and size macros are available from kernel headers.

## Integration Points
It integrates with `s5p_mfc.c` variant descriptors (`mfc_drvdata_v10`, `mfc_buf_size_v10`) and with v6-plus command/operation paths that understand HEVC/VP9 and newer buffer layouts.

## Risks
The formulas encode hardware allocation contracts; off-by-one or alignment mistakes can underallocate firmware scratch/ME memory and cause DMA corruption or hardware timeouts. Codec numeric values must match firmware expectations. Because the header layers on v8 definitions, accidental reuse of an older register offset for v10-only functionality is a migration risk.

## Test/Build Signals
Build signals are successful compilation of v10 variant descriptors and operations. Runtime signals include successful firmware load of `s5p-mfc-v10.fw`, HEVC/VP9 decode enumeration, HEVC encode programming, no init-buffer failures, and no watchdog reset during high-resolution workloads.
