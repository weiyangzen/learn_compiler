# Research: sources/linux/drivers/clk/qcom/clk-rcg.c

## Purpose
- Implements first-generation Qualcomm root clock generator primitives, including fixed-table RCGs, dynamic banked RCGs, bypass variants, pixel and escape-clock helpers, and the LCC glitch-free mux special case.
- Provides the older RCG programming model used before the more generalized `clk-rcg2.c` abstraction.

## Important APIs/Data Structures
- Core helpers translate between register fields and logical state: `ns_to_src()`, `src_to_ns()`, `md_to_m()`, `mn_to_md()`, `mn_to_ns()`, and `calc_rate()`.
- `configure_bank()` is the central routine for glitch-free dynamic RCG reprogramming using inactive banks.
- `_freq_tbl_determine_rate()` maps requested frequencies to static `freq_tbl` entries and optionally propagates parent-rate requests.
- Exported ops include `clk_rcg_ops`, `clk_rcg_floor_ops`, `clk_rcg_bypass_ops`, `clk_rcg_bypass2_ops`, `clk_rcg_pixel_ops`, `clk_rcg_esc_ops`, `clk_rcg_lcc_ops`, and `clk_dyn_rcg_ops`.

## Control Flow
- Parent lookup reads the current source-select field and maps it back through `parent_map`.
- Fixed-table set-rate selects a frequency-table entry, writes M/N and pre-divider fields, and handles reset/mode sequencing for the M/N counter.
- Dynamic RCG set-rate configures the inactive bank, optionally flips the bank select bit if the clock is enabled, and thereby performs a glitch-free switch.
- Specialized pixel and escape variants compute fractional `m/n` or divider values on top of the current parent selection instead of using pure table lookup.
- LCC clocks explicitly switch to XO during reprogramming so the M/N output path cannot stall the glitch-free mux when software thinks the clock is off.

## Dependencies
- Uses `clk-rcg.h` for frequency-table and register-layout structures.
- Depends on shared QCOM helper functions from `common.h` for source/frequency table lookup.
- Uses regmap, Linux CCF, and kernel math helpers for register updates and fractional calculations.

## Integration Points
- QCOM clock controller drivers instantiate `struct clk_rcg` or `struct clk_dyn_rcg`, point them at frequency tables, then choose the matching ops table for the hardware/consumer type.
- The bypass, pixel, escape, and LCC variants let SoC drivers reuse the same base structure for display, peripheral, and legacy clock blocks with special timing rules.
- Dynamic RCGs integrate where hardware exposes banked configuration and glitch-free switching between active/inactive state machines.

## Risks
- The implementation relies heavily on static frequency tables and correct parent-map descriptors; a wrong source encoding breaks both rate selection and parent reporting.
- Some specialized variants infer current parent/source from hardware before set-rate, so stale or unexpected register state can cause misprogramming.
- The LCC and dynamic-bank logic are designed to avoid mux deadlock; simplifying those paths would risk clock stalls during live reconfiguration.

## Test/Build Signals
- Multiple exported ops tables signal that this file is a shared library for many clock-controller drivers.
- Runtime validation includes correct parent reporting, expected rounded rates, and lack of timeout or debug warnings during bank flips and M/N programming.
- No standalone tests exist; validation is integration-based through the clocks that consume these ops.
