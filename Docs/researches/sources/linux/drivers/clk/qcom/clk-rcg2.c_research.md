# Research: sources/linux/drivers/clk/qcom/clk-rcg2.c

## Purpose
- Implements second-generation Qualcomm root clock generators with richer support for divider/mux/MND programming, floor and ceil policies, duty-cycle control, shared/parked RCGs, DFS-backed RCGs, display and PHY-specific fractional modes, and GPU ping-pong switching.
- Serves as the main reusable RCG library for newer Qualcomm clock controllers.

## Important APIs/Data Structures
- `update_config()` is the central hardware commit path that raises `CMD_UPDATE` and polls until the reconfiguration is accepted.
- `_freq_tbl_determine_rate()` and `_freq_tbl_fm_determine_rate()` implement request resolution for single-table and multi-configuration tables.
- `clk_rcg2_calc_mnd()` computes `m/n/pre_div` from arbitrary requested rates for GP clocks.
- `__clk_rcg2_configure_parent()` and `__clk_rcg2_configure_mnd()` split source selection from divisor and M/N programming.
- Exported ops families include baseline, floor, GP, frequency-multi, mux-closest, eDP pixel, byte, byte2, pixel, gfx3d, shared, shared-floor, shared-no-init-park, and DP variants.
- `qcom_cc_register_rcg_dfs()` and the internal DFS ops allow hardware-managed performance levels to be surfaced through the CCF.

## Control Flow
- Baseline parent/set-rate paths read or write the CFG/M/N/D registers, then commit changes through `update_config()`.
- Frequency-table rates are either selected directly from the table or, for multi-config entries, by choosing the best parent/source configuration for the requested rate.
- GP clocks compute fresh M/N and divider values from parent and requested rates instead of using a static table.
- Shared RCGs cache a parked configuration when disabled, force-enable the root only around safe source switching, and restore the cached state when re-enabled.
- DFS registration checks a hardware enable bit and, if present, swaps the clock into DFS-specific ops that lazily populate a synthetic frequency table from hardware level registers.
- Specialized display/link variants implement fractional tables or rational approximations tailored to eDP, byte, pixel, and DP clocking needs.
- GFX3D logic intentionally ping-pongs between PLL parents so one PLL can be reprogrammed while the clock temporarily runs from another source.

## Dependencies
- Depends on `clk-rcg.h` for all container and table types and on `common.h` for source and frequency lookup helpers.
- Uses regmap, CCF internals, rational approximation helpers, math helpers, and slab allocation.
- Shared RCG and DFS logic assumes controller drivers fill fields like `safe_src_index`, `cfg_off`, and `parent_map` correctly.

## Integration Points
- This file is a library layer for many Qualcomm controller drivers that embed `struct clk_rcg2` objects and select an ops family matching each clock’s semantics.
- DFS support integrates with controllers where consumers can change clock levels through separate hardware-owned registers.
- Shared RCG parking is an explicit integration point with GDSC and power-domain sequencing, preventing roots from getting stuck when parents disappear.
- Display and PHY-related clocks rely on the specialized ops tables rather than implementing their own fractional logic.

## Risks
- The file contains many subtly different policy variants; choosing the wrong ops family for a clock can break rate rounding, parent propagation, or power sequencing.
- Shared RCG logic deliberately caches parked state outside hardware; stale cache contents would misreport parents and rates while the clock is disabled.
- DFS frequency-table population depends on parent registration order and on hardware-owned state remaining coherent with the CCF view.
- Several specialized paths read current hardware source/divider settings before programming, so unexpected boot firmware state can influence behavior.

## Test/Build Signals
- The many `EXPORT_SYMBOL_GPL` ops tables are the clearest build signal that this is a shared implementation layer.
- Runtime validation includes successful `CMD_UPDATE` completion, correct duty-cycle reporting, safe shared-RCG parking, and expected display/link fractional rates.
- No direct tests exist; integration testing in SoC clock drivers and display/GPU subsystems is the practical validation path.
