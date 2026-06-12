# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_link_encoder.h

## Purpose
This header defines DCN201 DPCS register and mask extensions plus the DCN201 link encoder constructor.

## Important APIs/Data Structures
Macros `DPCS_DCN201_MASK_SH_LIST` and `DPCS_DCN201_REG_LIST` extend DCN2 DPCS definitions with raw lane override registers, DP alt-mode fields, TX power/MPLL fields, width/rate fields, and DP reference clock enable. The declared API is `dcn201_link_encoder_construct()`.

## Control Flow
There is no executable flow. Resource files expand the macros to build register tables and call the constructor.

## Dependencies
It includes `dcn20/dcn20_link_encoder.h` and relies on link encoder register helper macros such as `LE_SF`, `SRI_IX`, and DCN2 DPCS list macros.

## Integration Points
The header lets DCN201 resource code instantiate link encoder registers compatible with the DCN201 implementation while still using DCN20/Dcn10 base structures.

## Risks
The extension list must match the fields read by `dcn201_link_encoder.c`, especially `RDPCS_PHY_DPALT_DISABLE` and `RDPCS_PHY_DPALT_DP4`. Missing raw lane registers can break PHY sequence code inherited from lower layers.

## Test/Build Signals
Compile-time expansion validates field and register names. Runtime signals are correct alt-mode detection, PHY control, and link capability calculation.
