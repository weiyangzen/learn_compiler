# Research: sources/linux/drivers/clk/qcom/clk-hfpll.h

## Purpose
- Declares the data contract for HFPLL-backed clocks and the exported ops implemented in `clk-hfpll.c`.
- Separates per-instance register layout and limits from the generic control algorithm.

## Important APIs/Data Structures
- `struct hfpll_data` captures all register offsets, static configuration values, VCO-selection knobs, and rate limits for one HFPLL block.
- `struct clk_hfpll` stores the `hfpll_data` pointer, an `init_done` flag, embedded `clk_regmap`, and a spinlock.
- `to_clk_hfpll()` is the standard cast helper used by the implementation.
- `clk_ops_hfpll` is declared as the exported CCF ops table.

## Control Flow
- Platform drivers statically populate `hfpll_data`, assign `clk_ops_hfpll` in `clk_init_data`, embed the struct in a controller description, then register it through the common clock framework.
- The implementation uses the stored min/max rate and optional VCO metadata to constrain runtime set-rate behavior.

## Dependencies
- Includes `<linux/clk-provider.h>` and `<linux/spinlock.h>`.
- Depends on `clk-regmap.h` for the regmap-backed clock wrapper.
- Requires the implementation file for actual behavior.

## Integration Points
- HFPLL users in QCOM clock drivers rely on this header to describe hardware without reimplementing mode transitions.
- The explicit `user_vco_mask` and `low_vco_max_rate` fields integrate platform policy about when to switch oscillator ranges.

## Risks
- The API surface is compact but hardware-specific; incorrect register offsets or rate bounds will not be caught at compile time.
- The `init_done` state in the runtime struct means the lifetime assumptions of the owning driver matter.

## Test/Build Signals
- Build-time validation is driven by successful static initialization and linkage against `clk-hfpll.c`.
- Runtime correctness is visible through rate rounding, lock behavior, and absence of illegal VCO selection around `low_vco_max_rate`.
