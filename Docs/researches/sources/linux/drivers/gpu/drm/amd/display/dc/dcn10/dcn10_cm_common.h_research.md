# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_cm_common.h

## Purpose
This header defines the register descriptor structures and function prototypes used by DCN1 color-management helper code.

## Important APIs/Data Structures
Macros `TF_HELPER_REG_FIELD_LIST`, `TF_HELPER_REG_LIST`, and `TF_CM_REG_FIELD_LIST` generate fields for shifts, masks, and register addresses. Important structures are `xfer_func_shift`, `xfer_func_mask`, `xfer_func_reg`, `cm_color_matrix_shift`, `cm_color_matrix_mask`, and `color_matrices_reg`. It declares all public helper functions from `dcn10_cm_common.c`.

## Control Flow
There is no executable control flow. The macro lists define the shape expected by register helper macros, then prototypes expose color matrix, transfer function, conversion, and readback helpers.

## Dependencies
The header relies on display core types such as `struct dc_context`, `struct pwl_params`, `struct pwl_result_data`, `struct curve_points3`, and `struct dc_transfer_func` being visible to includers through surrounding AMD display headers.

## Integration Points
Generation-specific DPP/OPP files provide concrete register address, shift, and mask tables matching these structures, then pass them into the common helpers.

## Risks
Macro-generated structures must stay aligned with the fields used by `REG_SET_*` calls. The field name `exp_resion_start_segment` preserves a hardware/header spelling and must match masks.

## Test/Build Signals
Compile-time failures in users usually indicate missing field definitions or mismatched generated register tables. Runtime validation comes from correct CSC and LUT programming through the `.c` helper.
