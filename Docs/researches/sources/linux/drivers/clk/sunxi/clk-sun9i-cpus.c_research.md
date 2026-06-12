# Research: sources/linux/drivers/clk/sunxi/clk-sun9i-cpus.c

## Purpose
Implements the A80 CPU subsystem clock as a custom composite clock with parent muxing plus special divider behavior. One parent, PLL4, requires an extra pre-divider stage before the main divider.

## Important APIs/data structures
- `struct sun9i_a80_cpus_clk`: `clk_hw` plus register pointer.
- `sun9i_a80_cpus_clk_round()`: core helper that computes divider and optional PLL4 pre-divider values.
- `sun9i_a80_cpus_clk_determine_rate()`: searches all parents for the highest achievable rate not above the request.
- `sun9i_a80_cpus_clk_ops`: rate-oriented custom ops used inside a composite registration.

## Control flow
`sun9i_a80_cpus_setup()` maps the register, fills parent names, allocates a `clk_mux`, and registers a composite clock whose mux uses generic ops while rate handling uses the custom CPU clock ops. At runtime, `determine_rate()` checks each parent, optionally allowing `CLK_SET_RATE_PARENT`, and computes the best child rate through `sun9i_a80_cpus_clk_round()`. `set_rate()` reads the active parent from hardware, computes the divider fields, and writes both the main divider and PLL4 pre-divider under a global spinlock.

## Dependencies
- CCF composite and mux infrastructure.
- OF-only registration via `CLK_OF_DECLARE`.
- MMIO helpers and a shared spinlock.

## Integration points
- Compatible string: `allwinner,sun9i-a80-cpus-clk`.
- Parent order matters because index `3` is hard-coded as the PLL4 path needing pre-division.
- Exposes one CPU clock provider to the rest of the SoC clock tree.

## Risks
- The special PLL4 handling is encoded numerically; a DT parent-order mismatch would corrupt rate programming.
- Cleanup is manual and partial; failures after registration can leak component allocations.
- `set_rate()` infers behavior from the currently selected parent, so sequencing with parent changes matters.

## Test/build signals
- Built as an OF-declared boot-time clock.
- Key runtime signals are successful rate negotiation across parent changes and correct divider programming when PLL4 is selected.
- No direct tests; CPU stability under DVFS-like changes is the practical validation.
