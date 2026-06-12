# Research: sources/linux/drivers/clk/at91/clk-programmable.c

## Purpose
This file implements AT91 programmable clocks (`prog0`..`prog7` / PCKs). These clocks combine parent selection with either shift-based or direct-divisor prescaling, depending on the SoC generation.

## Important APIs/Data Structures
- `struct clk_programmable` stores the regmap, clock ID, layout, optional mux table, and suspend snapshot.
- `struct clk_programmable_layout` from `pmc.h` tells the driver whether prescaling is power-of-two or direct-divisor encoded, where CSS bits live, and whether `slck/mck` special handling exists.
- `clk_programmable_determine_rate()`, `clk_programmable_set_parent()`, and `clk_programmable_set_rate()` implement the main policy.
- Exported layout instances `at91rm9200_programmable_layout`, `at91sam9g45_programmable_layout`, and `at91sam9x5_programmable_layout` capture hardware differences.
- `at91_clk_register_programmable()` is the constructor used by all SoC setup code and the DT compatibility layer.

## Control Flow
- Recalc reads `AT91_PMC_PCKR(id)` and interprets the prescaler according to layout rules: either `parent/(pres+1)` for direct mode or `parent >> pres` for shift mode.
- Determine-rate walks every parent, trying progressively stronger prescalers until the resulting rate is at or below the request, then keeps the closest under-target match.
- `set_parent()` writes CSS bits, optionally uses a mux table, and handles the older `AT91_PMC_CSSMCK_MCK` encoding when a separate `mck` parent slot exists.
- `set_rate()` validates either direct divisors or exact powers of two, then updates the prescaler field in `PCKR`.
- Save/restore captures parent, parent rate, and realized output rate; restore reapplies the parent first and then the prescaler.

## Dependencies
- Linux common clock framework and mux translation helpers.
- PMC register definitions for `PCKR` and CSSMCK behavior.
- Layout metadata from `pmc.h` plus parent arrays built by SoC setup files.
- Legacy standalone OF registration through `dt-compat.c`.

## Integration Points
- Programmable clocks are exported as `prog*` parents for system PCKs and as optional selectable parents for other clock domains in SoC setup files.
- Different SoCs reuse the same implementation by swapping only the layout description and parent inventory.
- Context save/restore ties into the PMC-wide suspend logic in `pmc.c`.

## Risks
- Hardware encodings vary significantly between RM9200, SAM9G45, SAM9x5, and newer direct-prescale designs; selecting the wrong layout silently misprograms both rate and parent.
- Determine-rate prefers under-target results rather than nearest-above/nearest-below symmetry, so consumer expectations must match that policy.
- Save/restore relies on cached parent rate and output rate instead of full raw register snapshots, which is simpler but less robust against firmware mutations.

## Test/Build Signals
- Build signal: layout exports and constructor prototypes must remain consistent across `pmc.h` users.
- Runtime signal: `prog*` clocks should switch parents and prescalers through `PCKR`, with `recalc_rate()` matching the configured mode.
- Suspend/resume signal: programmable clocks should restore parent and divider ordering correctly after `clk_restore_context()`.
- Failure signal: invalid CSS selections or non-power-of-two divisors in shift mode return `-EINVAL`.
