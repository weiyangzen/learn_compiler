# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.h

## Purpose
This header defines the DCN10 link encoder register surface, field metadata, concrete object, and exported link-encoder routines. It also carries shared field lists used by later DCN generations.

## Important APIs/Data Structures
Register groups include AUX, HPD, common DIG/DP link encoder registers, DCN10-specific registers, and many DPCS/UNIPHY fields for DCN20 and newer. `struct dcn10_link_enc_registers` is large and covers DIG, DP, DCCG, UNIPHY, DPCS, indirect lane, TMDS, and clock registers. `struct dcn10_link_encoder` embeds `struct link_encoder base` plus register/shift/mask pointers.

## Control Flow
The header has no executable flow. Its macros shape generated register tables and expose function prototypes used by DCN10 and inherited by later generations.

## Dependencies
It includes `link_encoder.h` and expects generated register macros, signal/link enums, GPIO types, and display timing structures from the surrounding AMD Display Core include environment.

## Integration Points
DCN10 construction and DCN20 inheritance both depend on this header. Function prototypes define the public surface for DP/TMDS output enabling, lane settings, PHY patterns, MST allocation, HPD, AUX, PSR, and capability reporting.

## Risks
Because later generations append to the DCN10 field structures, changes here can affect multiple ASIC families. Large macro field lists are vulnerable to missing fields, duplicate semantic names, and register availability differences.

## Test/Build Signals
Build failures commonly appear as missing generated register fields or struct member mismatches. Runtime validation should cover all exported callbacks used by `struct link_encoder_funcs`, especially inherited functions on DCN20+ targets.
