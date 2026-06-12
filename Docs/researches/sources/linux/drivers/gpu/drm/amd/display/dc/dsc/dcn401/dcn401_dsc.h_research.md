# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn401/dcn401_dsc.h

## Purpose
This header defines the DCN4.01 DSC register model and object layout. It extends the generic/DCN20 DSC concepts with DCN401-specific interrupt, memory power, output-buffer, rate-buffer, and forwarding status fields.

## Important APIs/Data Structures
Key definitions are `TO_DCN401_DSC`, `DSC_REG_LIST_SH_MASK_DCN401`, `struct dcn401_dsc_registers`, `DSC_FIELD_LIST_DCN401`, `struct dcn401_dsc_shift`, `struct dcn401_dsc_mask`, and `struct dcn401_dsc`. It declares all `dsc401_*` public operations.

## Control Flow
There is no runtime flow. The macro lists are consumed by ASIC register-table initialization, and `dsc401_construct` receives those tables so `dcn401_dsc.c` can use generic register helper macros.

## Dependencies
It includes `dsc.h`, `dscc_types.h`, `dcn20/dcn20_dsc.h`, and DRM DSC headers. The field-list macro deliberately includes `DSC_FIELD_LIST_DCN20` first, then adds DCN401-only fields.

## Integration Points
DCN401 resource construction code uses this header to instantiate DSC blocks. The implementation still uses shared `dsc_reg_values` from DCN20, which is the bridge between the shared PPS computation path and DCN401 register programming.

## Risks
The macro list is long and tightly coupled to generated register names. Field mismatches can compile only on some ASIC configurations. Reusing `DSC_FIELD_LIST_DCN20` means base-field changes affect DCN401 layout.

## Test/Build Signals
Compilation should be checked for every DCN401 ASIC header combination. Runtime signals are correct PPS programming, interrupt-control field programming, and successful waiting on `DSCRM_DSC_FORWARD_EN_STATUS`.
