# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_link_encoder.h

## Purpose
This header extends the DCN10 link encoder interface and register metadata for DCN20 DPCS, UNIPHY, AUX, FEC, and USB-C alt-mode support.

## Important APIs/Data Structures
`DCN2_AUX_REG_LIST`, `UNIPHY_MASK_SH_LIST`, `DPCS_MASK_SH_LIST`, `DPCS_DCN2_MASK_SH_LIST`, and `LINK_ENCODER_MASK_SH_LIST_DCN20` define the expanded register surface. `struct mpll_cfg` stores PLL and transmitter configuration values. `struct dpcssys_phy_seq_cfg` stores lane enablement and PHY sequence settings. `struct dcn20_link_encoder` embeds `struct dcn10_link_encoder enc10` plus `phy_seq_cfg`.

## Control Flow
The header has no executable flow. It declares DCN20-specific functions for FEC, state readback, DP output enable, alt-mode detection, max capability, and construction.

## Dependencies
It includes `dcn10/dcn10_link_encoder.h`, inheriting the DCN10 concrete object, register structs, and function prototypes.

## Integration Points
DCN20 resource code uses the macros to declare register tables and calls `dcn20_link_encoder_construct` to expose a generic `link_encoder`. Later generations also rely on fields appended to the shared DCN10 link-encoder shift/mask structs.

## Risks
This header is broad and highly hardware-specific. Field-list errors can affect FEC, AUX, DPCS PLL, DP alt-mode, or lane controls. The `#if 0` section in `dpcssys_phy_seq_cfg` documents unimplemented configuration members; code must not assume those settings are active.

## Test/Build Signals
Build signals include successful generated field resolution for DPCS and AUX additions. Runtime validation should cover FEC controls, AUX init, USB-C alt-mode lane limits, and DP link enablement at RBR/HBR/HBR2/HBR3.
