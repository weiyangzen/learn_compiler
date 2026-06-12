# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v12.h

## Purpose
`regs-mfc-v12.h` defines the incremental hardware contract for MFC v12, including larger context/CPB sizes, the v12 firmware/port identity, VP9 encode ID, v12 padding/alignment, and v12 encoder motion-estimation size formulas.

## Important APIs/Data Structures
Key macros are `MFC_CTX_BUF_SIZE_V12`, codec-specific decode/encode context sizes, `MAX_FW_SIZE_V12`, `MAX_CPB_SIZE_V12`, `MFC_VERSION_V12`, `MFC_NUM_PORTS_V12`, `S5P_FIMV_CODEC_VP9_ENC`, `MFC_CHROMA_PAD_BYTES_V12`, `S5P_FIMV_D_ALIGN_PLANE_SIZE_V12`, and `ENC_V120_*_ME_SIZE()` formulas. The formulas explicitly wrap results in `ALIGN(..., 256)`.

## Control Flow
The header has no runtime control flow. Its constants are consumed after device-tree matching selects the v12 variant in `s5p_mfc.c`; later buffer allocation and register setup paths rely on these values.

## Dependencies
It includes `<linux/sizes.h>` and `regs-mfc-v10.h`, so all lower-generation register and codec definitions remain visible. It depends on the kernel `ALIGN` and `DIV_ROUND_UP` helper macros.

## Integration Points
The main visible integration point is `mfc_drvdata_v12` in `s5p_mfc.c`, which uses these sizes, firmware name `s5p-mfc-v12.fw`, and version bit `MFC_V12_BIT`. Decode format selection also exposes v12-only planar YUV420/YVU420 formats in `s5p_mfc_dec.c`.

## Risks
v12 changes CPB size and alignment requirements, so using older v10 sizing on v12 would be unsafe. `s5p_mfc_load_firmware()` has a v12-specific reload path because firmware transfer can fail on repeated runs; this makes firmware lifecycle more sensitive than earlier generations. VP9 encode ID support must line up with operation-code handling not shown in this file.

## Test/Build Signals
Build signals include compiling the v12 variant and v12-only format paths. Runtime signals are successful probe of `tesla,fsd-mfc`, repeated open/close cycles with `s5p-mfc-v12.fw`, v12 planar YUV decode buffers aligned to 256 bytes, and no firmware SYS_INIT failure on second use.
