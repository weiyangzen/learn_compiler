# Research: sources/linux/drivers/clk/mxs/clk-frac.c

## Purpose
Implements the MXS fractional divider clock type used where output rate is encoded as a fixed-point fraction of the parent plus a hardware busy bit.

## Important APIs/Data Structures
- `struct clk_frac` stores the MMIO register, bitfield geometry, and busy-bit position for one fractional divider.
- `clk_frac_recalc_rate()` computes `parent * div / 2^width`.
- `clk_frac_determine_rate()` chooses the nearest representable divider not exceeding the parent rate.
- `clk_frac_set_rate()` rewrites the bitfield under `mxs_lock` and then waits for hardware to go idle.
- `mxs_clk_frac()` constructs and registers the clock.

## Control Flow
The registration path is thin; most logic lives in the `clk_ops`. Rate determination validates that the target is not above the parent and that the encoded divider is nonzero, then `set_rate` mirrors that calculation, writes the new field, and blocks on the busy bit before returning.

## Dependencies
Uses low-level `readl_relaxed()` and `writel_relaxed()`, the common clock framework request path, and the shared `mxs_lock`/`mxs_clk_wait()` infrastructure.

## Integration Points
MXS SoC clock-tree code uses this primitive for SAIF fractional clocks, where audio consumers need rates finer than the plain integer divider blocks provide.

## Risks
The rate math rounds upward after fixed-point truncation, so callers can see small representation error. A zero divider is rejected, and any mismatch between declared field width and hardware encoding can either underflow rates or stall on the busy wait.

## Test/Build Signals
Compile coverage comes from i.MX23 and i.MX28 builds. Runtime coverage should exercise audio clock rate changes and verify the resulting SAIF clock lands near the requested value without timing out.
