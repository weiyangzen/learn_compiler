# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh71x0.c

## Purpose
This file is the shared JH71X0 clock-operation layer used by multiple StarFive clock drivers. It turns a compact register encoding into common clock framework operations for gates, dividers, fractional dividers, muxes, mux+divider combinations, and inversion.

## Important APIs/Data Structures
Key helpers are `jh71x0_clk_reg_get()` and `jh71x0_clk_reg_rmw()`. The file defines separate `clk_ops` tables for gate, div, frac-div, gated-div, mux, gated-mux, mux+div, gated-mux+div, and invert clocks. `starfive_jh71x0_clk_ops()` chooses the correct ops table from the encoded `max` field, and `jh71x0_clk_get()` returns onecell clock hardware by index.

## Control Flow
Runtime operations are thin register manipulations guarded by `priv->rmw_lock`. Rate determination clamps to requested ranges, divider limits, and the special fractional-divider range. Optional debugfs support exposes the raw control register for each clock. The file exports the ops selector and provider callback as GPL symbols for SoC-specific drivers.

## Dependencies
It depends on the shared register encoding from `clk-starfive-jh71x0.h`, Linux clock-provider helpers, debugfs, MMIO accessors, and device-managed memory for debugfs regsets.

## Integration Points
All StarFive SoC/domain drivers in this subset rely on `starfive_jh71x0_clk_ops()` during probe and on `jh71x0_clk_get()` for OF clock-provider registration.

## Risks
This file is the semantic core of the StarFive tree. Any change to the `max` encoding or rate-clamping logic affects every SoC-specific table. The helpers also assume one register per clock at `base + 4 * idx`, so table/index mismatches can corrupt unrelated clocks.

## Test/Build Signals
Signals include successful symbol export, correct ops selection for each encoded clock type, sane divider rounding, and correct debugfs register exposure when `CONFIG_DEBUG_FS` is enabled.
