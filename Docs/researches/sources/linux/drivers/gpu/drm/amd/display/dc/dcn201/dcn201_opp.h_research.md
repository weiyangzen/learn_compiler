# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_opp.h

## Purpose
This header defines the DCN201 OPP wrapper and register macro aliases, largely reusing DCN20 OPP fields with a DCN201 register list.

## Important APIs/Data Structures
Key macros are `TO_DCN201_OPP`, `OPP_REG_LIST_DCN201`, `OPP_MASK_SH_LIST_DCN201`, and `OPP_DCN201_REG_FIELD_LIST`. Structures are `dcn201_opp_shift`, `dcn201_opp_mask`, `dcn201_opp_registers`, and `dcn201_opp`. The constructor is `dcn201_opp_construct()`.

## Control Flow
The header has no runtime flow. Resource code expands the register and mask lists, then constructs the OPP wrapper.

## Dependencies
It includes `dcn20/dcn20_opp.h` and depends on DCN10/DCN20 OPP register-list macros plus generic `output_pixel_processor`.

## Integration Points
`dcn201_opp.c` consumes the wrapper and tables. DCN201 resource builders use the header to create OPP instances that share DCN20 masks but include DPG and `FMT_422_CONTROL` registers.

## Risks
The register list combines `OPP_REG_LIST_DCN10`, `OPP_DPG_REG_LIST`, and `FMT_422_CONTROL`; if DCN201 differs beyond that, inherited helper behavior may be incomplete. The struct includes a safety flag whose lifecycle is not visible in this subset.

## Test/Build Signals
Build should validate all OPP register and field names. Runtime validation includes OPP formatting, DPG blanking, stereo, and left-edge extra-pixel features.
