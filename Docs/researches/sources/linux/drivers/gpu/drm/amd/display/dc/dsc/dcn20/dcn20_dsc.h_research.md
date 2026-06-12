# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.h

## Purpose
This header defines the DCN20 DSC backend ABI: register lists, shift/mask lists, local enums, register-value staging structures, object layout, and exported helper prototypes used by later DSC generations.

## Important APIs/Data Structures
Key items are `TO_DCN20_DSC`, `DSC_REG_LIST_DCN20`, `DSC_REG_LIST_SH_MASK_DCN20`, `DSC_FIELD_LIST_DCN20`, `struct dcn20_dsc_registers`, `struct dcn20_dsc_shift`, `struct dcn20_dsc_mask`, `enum dsc_pixel_format`, `enum dsc_bits_per_comp`, `struct dsc_reg_values`, and `struct dcn20_dsc`. The header also declares all `dsc2_*` operations and shared helpers such as `dsc_prepare_config`.

## Control Flow
There is no runtime control flow, but macro expansion determines the register tables consumed by construction code. Consumers instantiate static register/shift/mask tables from these macros, then pass them to `dsc2_construct` so `dcn20_dsc.c` can use generic `REG_SET` and `REG_GET` helpers.

## Dependencies
It includes `dsc.h`, `dsc/dscc_types.h`, and DRM DSC declarations. It also assumes AMD register macro conventions such as `SR`, `DSC_SF`, and `DSC2_SF` are defined by including ASIC-specific register headers around it.

## Integration Points
DCN35 reuses `struct dcn20_dsc` and extends the field list with one fine-grain clock-gating field. DCN401 reuses `dsc_reg_values` and shared helper declarations while defining a separate object/register layout.

## Risks
Macro field order is part of the implicit ABI between shift and mask structs. Adding or reordering fields without matching register table generation breaks every register write. The large field list also makes partial-generation mistakes hard to spot in review.

## Test/Build Signals
Compile failures usually appear as missing fields in generated shift/mask/register initializers. Runtime signals are incorrect DSC PPS programming, broken readback, or failed enable paths on ASICs using this layout.
