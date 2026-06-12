# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/eed1_8/ia_css_eed1_8_param.h

## Purpose
This ISP parameter layout header belongs to the `eed1_8` atomisp ISP kernel area and documents the host-side contract for edge-enhancement denoise. Its main payload is `struct eed1_8_vmem_params` plus 1 other struct(s). The in-file comments identify this surface as: needed for VMEM_ARRAY

## Important APIs and Data Structures
- `struct eed1_8_vmem_params` fields: `e_dew_enh_x`, `e_dew_enh_y`, `e_dew_enh_a`, `e_dew_enh_f`, `chgrinv_x`, `chgrinv_a`, `chgrinv_b`, `chgrinv_c`, `fcinv_x`, `fcinv_a`, `fcinv_b`, `fcinv_c`, `tcinv_x`, `tcinv_a`, `tcinv_b`, `tcinv_c`.
- `struct eed1_8_dmem_params` fields: `rbzp_strength`, `fcstrength`, `fcthres_0`, `fc_sat_coef`, `fc_coring_prm`, `fc_slope`, `aerel_thres0`, `aerel_gain0`, `aerel_thres_diff`, `aerel_gain_diff`, `derel_thres0`, `derel_gain0`, `derel_thres_diff`, `derel_gain_diff`, `coring_pos0`, `coring_pos_diff`, `coring_neg0`, `coring_neg_diff`, and 11 more.
- Macros/constants: `EED1_8_FC_ENABLE_MEDIAN`, `EED1_8_CORINGTHMIN`, `NUM_PLANES`, `EED1_8_STATE_INPUT_BUFFER_HEIGHT`, `EED1_8_STATE_INPUT_BUFFER_WIDTH`, `EED1_8_STATE_LD_H_HEIGHT`, `EED1_8_STATE_LD_H_WIDTH`, `EED1_8_STATE_LD_V_HEIGHT`, `EED1_8_STATE_LD_V_WIDTH`, `EED1_8_STATE_D_HR_HEIGHT`, `EED1_8_STATE_D_HR_WIDTH`, `EED1_8_STATE_D_HB_HEIGHT`, `EED1_8_STATE_D_HB_WIDTH`, `EED1_8_STATE_D_VR_HEIGHT`, `EED1_8_STATE_D_VR_WIDTH`, `EED1_8_STATE_D_VB_HEIGHT`, `EED1_8_STATE_D_VB_WIDTH`, `EED1_8_STATE_RB_ZIPPED_HEIGHT`, `EED1_8_STATE_RB_ZIPPED_WIDTH`, `EED1_8_STATE_YC_HEIGHT`, plus 7 more.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `linux/math.h`, `type_support.h`, `vmem.h`, `ia_css_eed1_8_types.h`.
- Includes that are also in this work item by basename: `ia_css_eed1_8_types.h`.
- Other included contracts referenced by name: `linux/math.h`, `type_support.h`, `vmem.h`.
- Notable compile-time symbols referenced: `IA_CSS_NUMBER_OF_DEW_ENHANCE_SEGMENTS`, `ISP_VEC_NELEMS`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_eed1_8.host.c`, `ia_css_eed1_8.host.h`, `ia_css_eed1_8_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 148 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
