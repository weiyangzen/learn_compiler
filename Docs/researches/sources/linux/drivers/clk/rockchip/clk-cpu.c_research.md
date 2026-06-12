# Research: sources/linux/drivers/clk/rockchip/clk-cpu.c

## Purpose

This file implements Rockchip CPU-domain clocks. It coordinates CPU clock rate transitions with alternate parents, mux changes, and auxiliary divider programming so CPU clusters and their related debug/AXI clocks move between operating points safely.

## Important APIs/Data Structures

- `struct rockchip_cpuclk` stores the exported `clk_hw`, alternate parent clock, CPU clock register base, notifier block, rate table, register-layout description, and spinlock.
- `struct rockchip_cpuclk_rate_table` and `struct rockchip_cpuclk_reg_data` are consumed here but defined elsewhere; together they describe supported parent rates and the register transactions needed for each rate.
- `rockchip_cpuclk_pre_rate_change()` and `rockchip_cpuclk_post_rate_change()` are the core safe-transition routines for the single-main-PLL model.
- `rockchip_cpuclk_multi_pll_pre_rate_change()` and `rockchip_cpuclk_multi_pll_post_rate_change()` implement the lighter-weight multi-PLL variant.
- `rockchip_clk_register_cpuclk()` and `rockchip_clk_register_cpuclk_multi_pll()` are the two public registration entry points.

## Control Flow

- Registration for the classic model allocates `rockchip_cpuclk`, binds it to one primary parent and one alternate parent, enables the alternate parent permanently, registers a notifier on the primary parent, optionally copies the rate table, and then registers the CPU clock with CCF.
- During a parent PLL rate change, the notifier receives `PRE_RATE_CHANGE`. The driver validates the requested rate against its table, optionally pre-divides the alternate parent so the CPU output never exceeds the old operating point, applies any pre-mux settings, and remuxes the CPU domain to the alternate source.
- After the parent PLL finishes reprogramming, `POST_RATE_CHANGE` restores the main parent, applies post-mux settings, clears the temporary divider override, and programs the target divider set depending on whether the rate change was upward or downward.
- The multi-PLL variant skips the alternate-parent dance. It registers a composite mux/div clock and only changes dividers around pre/post events as needed for rate increases or decreases.
- `rockchip_cpuclk_recalc_rate()` reports the effective CPU rate by reading the core divider from hardware and dividing the current parent rate.

## Dependencies

- Common clock framework notifier support and composite-clock helpers.
- MMIO register programming via `writel()` and `readl_relaxed()`.
- SoC-specific rate and register-layout tables supplied by Rockchip frontend clock drivers through `clk.h`.
- Spinlock protection because mux/divider sequences must be applied atomically with respect to concurrent clock operations.

## Integration Points

- SoC-specific Rockchip clock drivers call `rockchip_clk_register_cpuclk()` when they have a primary PLL plus alternate parent model, or `rockchip_clk_register_cpuclk_multi_pll()` when the CPU clock is naturally represented as a composite mux/div clock with notifier-managed divider updates.
- The driver depends on parent clocks already being registered under the names referenced in `parent_names[]`, because it resolves both the main and alternate parent using `__clk_lookup()`.
- The notifier attaches to the parent PLL clock, not the CPU clock itself, so safe-transition behavior is tightly coupled to the parent PLL helper implementation.

## Risks

- Safe-transition correctness depends entirely on the `rate_table` and `reg_data` contents supplied by SoC code. A wrong table entry can drive the CPU domain through invalid divider or mux states.
- The classic model leaves the alternate parent prepared and enabled after registration. That is intentional for transition latency, but it means power expectations must account for the alternate source staying on.
- The multi-PLL registration path allocates helper objects and a notifier-owned `rockchip_cpuclk` wrapper without an explicit teardown path in this file, so lifetime assumptions rely on Rockchip clock providers being effectively permanent.
- The code rounds multi-PLL notifier rates to the next kHz. If a rate table is not authored with that expectation, lookup failures are possible.

## Test/Build Signals

- Build signal: this file is part of the shared `clk-rockchip.o` object and depends on the common Rockchip `clk.h` definitions for rate-table and register-layout structures.
- Registration signal: the classic path should fail cleanly if fewer than two parents are supplied or the alternate/main parent clocks cannot be looked up.
- Runtime signal: on a parent PLL rate change, the notifier should execute both pre and post phases and leave the CPU clock sourced from the main parent with the expected divider values.
- Functional signal: `recalc_rate()` should track hardware divider state, so software-visible CPU rate should follow the register contents after notifier-driven transitions.
