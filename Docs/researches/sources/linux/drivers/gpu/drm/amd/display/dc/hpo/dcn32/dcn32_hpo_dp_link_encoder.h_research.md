# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn32/dcn32_hpo_dp_link_encoder.h

## Purpose
Declares DCN3.2 HPO DP link encoder construction and field mask support. It adapts the DCN3.1 link encoder model to the DCN3.2 register field set.

## Important APIs and Data Structures
- `DCN3_2_HPO_DP_LINK_ENC_MASK_SH_LIST()` lists DCN3.2 register fields for link clocks, DPHY control/status, test pattern, SAT, VCP rate, and SAT update.
- `dcn32_hpo_dp_link_enc_is_in_alt_mode()` is declared for function-table use.
- `hpo_dp_link_encoder32_construct()` constructs a DCN3.2 encoder using the DCN3.1 object structure.

## Control Flow
No runtime logic is present. The header supports register table generation and declares the constructor/callback implemented in the C file.

## Dependencies
It includes `link_encoder.h` and assumes the DCN3.1 HPO link encoder types are visible to compilation units that use the constructor.

## Integration Points
DCN3.2 resource definition code uses the mask list and constructor to bind hardware-specific metadata to the shared HPO link encoder implementation.

## Risks
The function prototype for `dcn32_hpo_dp_link_enc_is_in_alt_mode()` appears twice. The header does not include the DCN3.1 struct definition directly, so include order matters for users of `struct dcn31_hpo_dp_link_encoder`.

## Test and Build Signals
Compile-time signals include successful construction declarations and mask-field generation. Runtime validation comes from DCN3.2 link encoder callbacks using this metadata without register access faults.
