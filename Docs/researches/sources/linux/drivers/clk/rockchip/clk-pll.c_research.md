# Research: sources/linux/drivers/clk/rockchip/clk-pll.c

## Purpose

This file implements Rockchip PLL clocks across several hardware generations: RK3036/RK3328-style PLLs, RK3066/RK3188/RK3288-style PLLs, RK3399 PLLs, and RK3588 PLLs. It provides rate-table lookup, parameter readback, safe reprogramming, lock polling, and the top-level mux wrapping that switches between crystal, PLL output, and fallback sources.

## Important APIs/Data Structures

- `struct rockchip_clk_pll` is the central runtime object. It contains the exported PLL `clk_hw`, the top-level mode mux, notifier storage, register base, lock status metadata, PLL type, flags, copied rate table, lock pointer, and provider context.
- `rockchip_get_pll_settings()` searches the copied `struct rockchip_pll_rate_table` for an exact target rate, while `rockchip_pll_determine_rate()` picks the nearest supported rate from a descending table.
- Each PLL family has its own parameter accessors and `clk_ops`, such as `rockchip_rk3036_pll_get_params()`, `rockchip_rk3066_pll_set_params()`, `rockchip_rk3399_pll_recalc_rate()`, and `rockchip_rk3588_pll_set_rate()`.
- `rockchip_pll_wait_lock()`, `rockchip_rk3036_pll_wait_lock()`, `rockchip_rk3399_pll_wait_lock()`, and `rockchip_rk3588_pll_wait_lock()` encode the family-specific lock-detection backends.
- `rockchip_clk_register_pll()` is the common public registration helper that builds both the visible mode mux and the underlying PLL clock.

## Control Flow

- Registration first allocates one `rockchip_clk_pll`, constructs the outer mode mux that selects between crystal/slow mode and the real PLL output, registers that mux clock under the public name, then registers the actual PLL clock internally as `"pll_<name>"`.
- If a rate table is supplied, registration copies it and chooses family-specific `clk_ops` that support `determine_rate` and `set_rate`; otherwise it falls back to recalc/enable/disable-only operations.
- During rate programming, most families first move the outer mux away from normal PLL mode to a slow source, then program the family-specific PLL registers, wait for lock, and finally restore normal mode.
- RK3036 and RK3399 families support fractional mode via explicit `frac` and `dsmpd` fields. RK3066-style PLLs use reset and bypass sequencing instead of the same register layout. RK3588 PLLs use `m`, `p`, `s`, and `k` parameters and optionally double the output for DDR PLLs.
- Several families implement an `init` callback that, when `ROCKCHIP_PLL_SYNC_RATE` is set, compares current hardware PLL parameters against the rate table and proactively normalizes them to the canonical table entry.

## Dependencies

- Common clock framework for muxes, PLL clocks, and parent-rate propagation.
- Regmap for some lock-status polling paths through the provider’s GRF.
- Rockchip provider context and rate-table definitions from `clk.h`.
- MMIO access, delay helpers, and polling helpers for hardware lock and reset timing.

## Integration Points

- SoC-specific Rockchip clock drivers call `rockchip_clk_register_pll()` with the provider context, PLL type, mode register geometry, rate table, and flags for each PLL instance in the SoC.
- The visible public clock is actually the outer mux, while the raw PLL output is an internal child clock named `"pll_<name>"`. That lets the framework switch to safe parents during reprogramming without exposing the detail to consumers.
- GRF availability influences which operation sets can support full rate changes for some families, especially RK3066-style PLLs that use the generic regmap-based lock polling helper.

## Risks

- Every supported PLL family has distinct register layouts and sequencing rules. Mixing type, rate table, or mode register geometry incorrectly can produce silent but catastrophic misprogramming.
- Rate changes rely on exact table matches. If a requested rate is not present, the set-rate callbacks fail rather than synthesizing arbitrary parameters.
- Recovery on lock timeout is best-effort: the code attempts to restore previously read parameters, but if the original snapshot was already inconsistent or the hardware is unstable, the clock can still be left in a bad state.
- Registration creates two linked clocks per PLL. Consumers see only the mux clock, so debugging often requires understanding both the visible wrapper and the hidden `"pll_<name>"` implementation clock.

## Test/Build Signals

- Build signal: this file is one of the largest shared Rockchip helpers and depends on `clk.h` definitions for PLL types, provider context, and rate-table layouts.
- Registration signal: `rockchip_clk_register_pll()` should fail early if the parent-count expectations for the selected PLL type are not met.
- Runtime signal: successful set-rate operations should switch to slow mode, program the family-specific registers, wait for lock, and then restore normal mode.
- Sync signal: when `ROCKCHIP_PLL_SYNC_RATE` is enabled, the family-specific `init` callback should detect hardware parameters that do not match the canonical table entry and adjust them at init time.
- Status signal: `recalc_rate()` should reconstruct the same frequency implied by the family-specific register fields, including fractional and DDR-specific behavior where applicable.
