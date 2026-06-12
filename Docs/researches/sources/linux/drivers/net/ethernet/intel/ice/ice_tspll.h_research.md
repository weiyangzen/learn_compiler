# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_tspll.h

## Purpose
`ice_tspll.h` declares TSPLL parameters, constants, and public functions for CGU/TSPLL, PPS, and SyncE bypass control in the ice driver.

## Important APIs/data structures
`struct ice_tspll_params_e82x` stores E82x reference pre-divider, post-PLL divisor, feedback divisor, and fractional divisor used by `ice_tspll.c`. Constants define E825-C mux selections and fixed TSPLL divisor fields: `ICE_CGU_NET_REF_CLK0`, `ICE_CGU_REF_CLK_BYP0`, `ICE_CGU_REF_CLK_BYP0_DIV`, `ICE_CGU_REF_CLK_BYP1`, `ICE_CGU_REF_CLK_BYP1_DIV`, `ICE_TSPLL_CK_REFCLKFREQ_E825`, `ICE_TSPLL_NDIVRATIO_E825`, and `ICE_TSPLL_FBDIV_INTGR_E825`. Public declarations cover initialization, PPS output, bypass mux active query/configuration, and SyncE Ethernet divider configuration.

## Control flow
The header does not execute control flow. It separates TSPLL users from implementation details by exposing `ice_tspll_init()` and E825-C-specific control functions while keeping MAC-specific register sequencing in `ice_tspll.c`.

## Dependencies
It depends on forward-visible `struct ice_hw` and `enum ice_synce_clk` definitions from broader ice headers. The implementation also relies on `enum ice_tspll_freq` and `enum ice_clk_src` from `ice_type.h`.

## Integration points
PTP initialization can call `ice_tspll_init()`. DPLL/SyncE code can query/configure E825-C bypass muxes and Ethernet dividers. PPS control can call `ice_tspll_cfg_pps_out_e825c()`.

## Risks
The API surface mixes generic initialization with E825-C-specific helpers; callers must gate by MAC capability. Constants encode hardware register values and should track CGU documentation. The parameter struct currently names E82x-specific fields and should not be reused blindly for E825-C.

## Test/build signals
Build signals include clean compilation of callers against the declarations and no enum/type visibility failures. Runtime signals are provided by the implementation: successful TSPLL lock during initialization, PPS output toggling on E825-C, and SyncE mux/divider configuration without CGU read/write errors.
