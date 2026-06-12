# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn314/dcn314_optc.h

## Purpose
This header defines DCN 3.1.4 OPTC register and mask/shift lists and exposes the DCN314 timing-generator initializer.

## Important APIs/Data Structures
- `OPTC_COMMON_REG_LIST_DCN3_14(inst)` lists the OTG, ODM, VTG, CRC, GSL, DSC, DRR, pipe-update, and interrupt registers used by DCN314 OPTC instances.
- `OPTC_COMMON_MASK_SH_LIST_DCN3_14(mask_sh)` maps those registers to the fields accessed by the DCN314/parent OPTC code.
- `dcn314_timing_generator_init()` is the public initializer for assigning the DCN314 vtable and timing limits.

## Control Flow
The header contributes compile-time table initializers only. Resource files expand the register-list and field-list macros, then `dcn314_optc.c` consumes the resulting register, shift, and mask tables through `REG_*` helper macros.

## Dependencies
It includes `dcn10/dcn10_optc.h` for base OPTC definitions. The macros require including code to define `SRI`, `SR`, and `SF`, and they rely on generated DCN314 register constants.

## Integration Points
The header is used by DCN314 resource setup to bind hardware register addresses and fields to the generic `struct optc` instance. It also provides the only public symbol needed to initialize the DCN314 timing-generator behavior.

## Risks
Any mismatch between this field list and the fields used by inherited DCN31/DCN30 helpers can break either compilation or runtime register programming. Missing newer fields can silently prevent derived features from being exposed through function-table helpers.

## Test/Build Signals
Compilation of DCN314 resource code is the main build signal. Runtime signals include successful use of ODM memory config, horizontal timing division manual mode, pipe-update status fields, CRC, DRR, and interrupt destination programming.
