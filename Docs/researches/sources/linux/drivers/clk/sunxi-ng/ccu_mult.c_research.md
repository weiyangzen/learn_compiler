# Research: sources/linux/drivers/clk/sunxi-ng/ccu_mult.c

## Purpose
This file implements `clk_ops` for multiplier-only SUNXI CCU clocks, typically `parent * N` PLL-like clocks with optional gating and muxed parents.

## Important APIs/Data Structures
- `ccu_mult_find_best()` searches the multiplier range for the best rate not exceeding the target.
- `ccu_mult_determine_rate_helper()` adapts multiplier search for parent selection via mux helpers.
- `ccu_mult_recalc_rate()` reads the multiplier field and applies it to the parent rate.
- `ccu_mult_set_rate()` writes the selected multiplier field under the shared lock.
- `ccu_mult_ops` exports the full operations table.

## Control Flow
- Enable, disable, and enabled-state checks delegate to the gate helpers.
- Determine-rate uses `ccu_mux_helper_determine_rate()` so parent choice can participate.
- `set_rate()` calculates the best multiplier from the current parent rate, rewrites the field, and leaves any lock polling to other layers.

## Dependencies
- Linux clock-provider and MMIO helpers.
- Local gate/multiplier metadata headers.

## Integration Points
- Used by SoC-specific PLL and multiplier clocks declared with `ccu_mult.h` macros.
- Cooperates with mux helpers when a multiplier clock has multiple possible parents.

## Risks
- Search policy is floor-style, not necessarily closest-rate, unless higher-level metadata changes the selection strategy upstream.
- No explicit hardware lock wait occurs after writes, so clocks needing PLL stabilization must layer additional logic or notifiers on top.

## Test/Build Signals
- Build signal is exported `ccu_mult_ops`.
- Runtime signals are correct multiplier-derived rates and functional gating/parent switching on instantiated clocks.
