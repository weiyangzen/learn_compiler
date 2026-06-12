# Research: sources/linux/drivers/clk/rockchip/clk-mmc-phase.c

## Purpose

This file implements Rockchip MMC sample/drive phase clocks. It models the hardware as a fixed divide-by-two clock with adjustable coarse 90-degree steps plus a fine delay chain, and it preserves programmed phase across parent clock rate decreases.

## Important APIs/Data Structures

- `struct rockchip_mmc_clock` stores the `clk_hw`, direct register pointer, optional GRF regmap/register pair, bit shift, cached phase, and a notifier block for clock-rate changes.
- `rockchip_mmc_get_phase()` decodes the coarse quadrant bits plus the optional fine-delay count into an approximate phase angle.
- `rockchip_mmc_set_phase()` converts a requested phase into coarse 90-degree steps and a bounded fine-delay count, then writes the encoded value either through GRF regmap or direct MMIO.
- `rockchip_mmc_clk_rate_notify()` caches the current phase before a parent-rate decrease and restores it after the rate change completes.
- `rockchip_clk_register_mmc()` is the public registration helper.

## Control Flow

- Registration allocates `rockchip_mmc_clock`, registers the clock with recalc and phase callbacks, then registers a notifier on the clock itself so it can react to subsequent rate changes.
- `recalc_rate()` always reports `parent_rate / 2`, matching the fixed MMC clock-generator divide-by-two stage.
- `set_phase()` first validates that the clock has a nonzero rate, then computes the coarse quadrant and fine-delay element count needed to approximate the requested phase.
- `get_phase()` performs the inverse calculation, reading back the encoded bits and reconstructing the approximate effective phase.
- When the clock rate is about to decrease, the notifier caches the current phase on `PRE_RATE_CHANGE`. On `POST_RATE_CHANGE`, if the cached value is valid, the driver reprograms the same logical phase for the new slower rate.

## Dependencies

- Common clock framework phase and notifier APIs.
- Regmap for GRF-backed phase control on platforms that expose the phase bits there.
- Raw MMIO access for platforms using direct control registers.
- Rockchip-local helper definitions from `clk.h`.

## Integration Points

- Used by Rockchip MMC host clock trees to provide sample or drive phase clocks that higher-level MMC tuning code can manipulate through the generic phase API.
- Supports either direct-register or GRF-backed phase control depending on whether the caller passes a valid `grf` regmap.
- The rate-change notifier ties this helper to the broader Rockchip clock tree so phase settings stay consistent when the underlying MMC source clock is slowed down.

## Risks

- Fine delay is inherently approximate; the code assumes a 60 ps delay element even though the hardware range is wider, so exact phase angles are not guaranteed.
- `set_phase()` warns that a zero rate usually indicates an orphaned or wrongly parented clock, so phase failures can be symptoms of tree-construction bugs rather than local encoding mistakes.
- The notifier intentionally only repairs phase after rate decreases, not increases, because increasing beyond the board’s validated capability is considered unsafe.

## Test/Build Signals

- Build signal: this file depends on notifier support, regmap, and the common clock phase APIs.
- Functional signal: `get_phase()` after `set_phase()` should return a value close to the requested angle modulo the delay-chain approximation.
- Tuning signal: after a parent clock frequency drop, the notifier should restore the cached logical phase automatically.
- Integration signal: both direct-register and GRF-backed variants should encode the same bit layout and produce comparable phase results.
