# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_tspll.c

## Purpose
`ice_tspll.c` configures the Clock Generation Unit TSPLL used by PTP and SyncE-capable ice devices. It programs reference clock frequency/source, disables sticky lock bits, validates PLL lock, provides fallback to internal TCXO, configures E825-C PPS output, and controls E825-C bypass mux/divider paths for recovered clocks.

## Important APIs/data structures
External APIs are `ice_tspll_init()`, `ice_tspll_cfg_pps_out_e825c()`, `ice_tspll_bypass_mux_active_e825c()`, `ice_tspll_cfg_bypass_mux_e825c()`, and `ice_tspll_cfg_synce_ethdiv_e825c()`. `e82x_tspll_params[]` maps `enum ice_tspll_freq` to E82x PLL divisors. Key enums are `ice_tspll_freq`, `ice_clk_src`, `ice_synce_clk`, and `ice_mac_type`. Register access goes through `ice_read_cgu_reg()` and `ice_write_cgu_reg()`.

## Control flow
`ice_tspll_init()` exits early for unsupported MACs, reads firmware-provided `hw->func_caps.ts_func_info`, validates frequency/source with `ice_tspll_check_params()`, disables sticky lock reporting, and calls MAC-specific `ice_tspll_cfg()`. On lock failure it retries with the default frequency and `ICE_CLK_SRC_TCXO`. E82x configuration uses `ice_tspll_cfg_e82x()` to disable PLL, program R9/R19/R22/R24 divisors/source, re-enable, sleep, and verify `ICE_CGU_RO_BWM_LF_TRUE_LOCK`. E825-C uses `ice_tspll_cfg_e825c()` with E825 register fields, R23/R24 handling, and `ICE_CGU_RO_LOCK_TRUE_LOCK`. SyncE helpers read/write R10/R11 mux fields and set divider load bits based on link speed.

## Dependencies
The file depends on `ice.h`, `ice_lib.h`, `ice_ptp_hw.h`, CGU register definitions, firmware capability parsing stored in `struct ice_hw`, and link speed constants from AdminQ definitions.

## Integration points
It integrates with PTP initialization, DPLL/SyncE control paths, hardware capability handling, and device logging. E825-C bypass functions are documented as called under `pf->dplls.lock`, so callers provide synchronization.

## Risks
Incorrect register sequencing can leave PLL disabled or unlocked. Frequency/source restrictions differ by MAC and TCXO path; invalid firmware capabilities return `-EINVAL`. SyncE divider selection supports only enumerated link speeds. Some helpers are E825-C-specific and return errors or behave incorrectly if called for the wrong MAC by higher layers.

## Test/build signals
Build signals include availability of CGU register macros and PTP hardware helpers. Runtime signals include debug logs showing current/new TSPLL configuration, no `CGU PLL failed to lock` warnings, successful fallback behavior when primary lock fails, valid PPS enable/disable writes, and recovered-clock mux/divider changes matching current link speed.
