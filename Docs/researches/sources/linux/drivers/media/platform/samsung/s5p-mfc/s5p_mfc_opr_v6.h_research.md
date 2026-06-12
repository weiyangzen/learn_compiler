# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v6.h

## Purpose
`s5p_mfc_opr_v6.h` declares the v6+ MFC operation/register providers and defines geometry and encoder-limit macros used by the v6+ hardware backend.

## Important APIs/Data Structures
- `MFC_CTRL_MODE_CUSTOM` aliases the v6+ control mode to SFR mode.
- `MB_WIDTH()`, `MB_HEIGHT()`, `S5P_MFC_DEC_MV_SIZE()`, `S5P_MFC_LCU_WIDTH()`, `S5P_MFC_LCU_HEIGHT()`, and `s5p_mfc_dec_hevc_mv_size()` provide macro formulas for macroblock/LCU and motion-vector sizing.
- Encoder bound macros define maximum/minimum limits for slice sizes, intra refresh, VBV size, loop filter offsets, frame-rate fields, profile/level values, CBR thresholds, and HEVC QP/filter limits.
- `s5p_mfc_init_hw_ops_v6()` returns the v6+ `struct s5p_mfc_hw_ops`.
- `s5p_mfc_init_regs_v6_plus()` returns the version-adjusted `struct s5p_mfc_regs`.

## Control Flow
The header has no executable flow. Its macros are expanded inside v6+ allocation, DPB sizing, and parameter-validation/programming code.

## Dependencies
It includes `s5p_mfc_common.h` and `s5p_mfc_opr.h`, and it relies on kernel helpers such as `DIV_ROUND_UP` being available through included headers.

## Integration Points
`s5p_mfc_opr.c` calls the declared initialization functions for v6+ hardware. `s5p_mfc_opr_v6.c` uses the sizing and limit macros while calculating buffers and programming codec parameters.

## Risks
The macro formulas encode hardware/firmware constraints. Incorrect rounding or limits can under-allocate buffers or reject/accept invalid V4L2 control settings. Since many macros are arithmetic expressions, callers must pass side-effect-free arguments.

## Test/Build Signals
Build coverage checks macro visibility and provider declarations. Runtime signals include successful v6+ DPB allocation for aligned and unaligned dimensions, HEVC motion-vector sizing, and controls respecting the declared encoder bounds.
