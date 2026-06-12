# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.h

## Purpose
Declares the DCN3.1 HPO DP stream encoder object and register metadata macros for DP stream, DP SYM32, SDP, audio, MSA, and stream mapper registers.

## Important APIs and Data Structures
- `struct dcn31_hpo_dp_stream_encoder_registers` stores register addresses.
- `struct dcn31_hpo_dp_stream_encoder_shift` and `struct dcn31_hpo_dp_stream_encoder_mask` store field metadata, including DCN4.2 APG clock fields.
- `struct dcn31_hpo_dp_stream_encoder` embeds `struct hpo_dp_stream_encoder`.
- `DCN3_1_HPO_DP_STREAM_ENC_REG_LIST()` and mask/field macros define register table contents.
- Manual MSA lane shift/mask macros normalize programming of MSA byte lanes.
- `dcn31_hpo_dp_stream_encoder_construct()` initializes the object.

## Control Flow
There is no executable control flow. The header provides the structure and generated field lists that the C implementation uses for register access.

## Dependencies
It includes DCN30 VPG, DCN31 APG, and `stream_encoder.h`. It relies on AMD register macro infrastructure and on the HPO stream encoder base type.

## Integration Points
Resource construction uses these macros to instantiate register tables. The C implementation uses the embedded base object to publish `hpo_dp_stream_encoder_funcs` to the rest of Display Core.

## Risks
The stream mapper macros cover four mapper controls and assume fixed stream instance indexing. Later-generation additions are represented by appended field lists; missing masks can disable optional behavior such as APG clock enable checks.

## Test and Build Signals
Compile-time register-table generation is the main signal. Runtime coverage comes from HPO stream construction and mode programming using the generated address/shift/mask tables.
