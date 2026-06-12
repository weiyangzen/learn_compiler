# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.h

## Purpose
This header defines the DCN21 link encoder wrapper and register/mask extensions for DPCS and link encoder resources.

## Important APIs/Data Structures
`struct dcn21_link_encoder` embeds `struct dcn10_link_encoder` and `struct dpcssys_phy_seq_cfg`. Macros `DPCS_DCN21_MASK_SH_LIST`, `DPCS_DCN21_REG_LIST`, and `LINK_ENCODER_MASK_SH_LIST_DCN21` add PHY fuse, DP alt-mode, soft reset, xbar, and scratch fields. It declares `dcn21_link_encoder_enable_dp_output()` and `dcn21_link_encoder_construct()`.

## Control Flow
There is no runtime flow in the header. Resource files expand the macros and pass tables to the constructor.

## Dependencies
It includes `dcn20/dcn20_link_encoder.h` and relies on DCN20 link encoder macros, DPCS register helpers, and link encoder data types.

## Integration Points
The DCN21 implementation uses the wrapper for PHY sequence configuration and the macro-generated fields for DP alt-mode and reference-clock control.

## Risks
The `LINK_ENCODER_MASK_SH_LIST_DCN21` macro appears to include register-list style entries (`SRI`, `SR`) in a mask-list macro, which is unusual and should be validated by the resource code that expands it. PHY field mismatches can break USB-C/DP enable.

## Test/Build Signals
Compile-time macro expansion is the main build signal. Runtime signals include correct PHY power/reference clock handling and DP link bring-up.
