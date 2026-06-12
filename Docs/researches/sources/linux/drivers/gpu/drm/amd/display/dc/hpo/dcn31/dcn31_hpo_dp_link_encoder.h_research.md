# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h

## Purpose
Declares the DCN3.1 HPO DP link encoder object, register lists, shift/mask field lists, constructor, and reusable helper APIs used by later HPO link encoder generations.

## Important APIs and Data Structures
- `struct dcn31_hpo_dp_link_encoder_registers` stores DP link encoder and RDPCSTX register addresses.
- `struct dcn31_hpo_dp_link_encoder_shift` and `struct dcn31_hpo_dp_link_encoder_mask` store field metadata.
- `struct dcn31_hpo_dp_link_encoder` embeds `struct hpo_dp_link_encoder`.
- `DCN3_1_HPO_DP_LINK_ENC_REG_LIST()` and mask macros generate register/field tables.
- Prototypes expose link PHY control, enable/disable, test pattern, MST allocation, throttled VCP, read state, FFE, and row-info helpers.

## Control Flow
The header defines no runtime logic but establishes the data layout and function signatures used by the C implementation and by DCN3.2/DCN4.2 code that reuses DCN3.1 functionality.

## Dependencies
It includes `link_encoder.h` and relies on register generation macros such as `SRI`, `SRII`, and `SE_SF` from the AMD display register framework.

## Integration Points
Generation-specific resource files use these macros to populate static register tables. DCN3.2 and DCN4.2 link encoder files include this header and reuse most DCN3.1 functions.

## Risks
Macro-generated register lists must match hardware register naming. The `RDPCSTX_PHY_CNTL6[5]` array limits supported transmitter indexing. Field lists are shared by multiple generations, so later hardware differences need explicit overrides.

## Test and Build Signals
Compilation of generated register tables is the main build signal. Runtime validation comes indirectly from all function-table calls using this structure without incorrect register offsets or field masks.
