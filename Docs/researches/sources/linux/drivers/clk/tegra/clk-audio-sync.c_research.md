# Research: sources/linux/drivers/clk/tegra/clk-audio-sync.c

## Purpose
Implements a software-defined Tegra audio sync source clock whose rate is stored in memory rather than derived from hardware registers. It gives the clock framework a controllable placeholder/source for audio synchronization paths.

## Important APIs/data structures
- `struct tegra_clk_sync_source` from the shared Tegra clock headers.
- `clk_sync_source_recalc_rate()`: returns the cached `sync->rate`.
- `clk_sync_source_determine_rate()`: rejects requests above `max_rate`.
- `clk_sync_source_set_rate()`: updates the cached rate.
- `tegra_clk_register_sync_source()`: allocation and CCF registration entry point.

## Control flow
Registration allocates `struct tegra_clk_sync_source`, fills its max-rate limit, attaches `tegra_clk_sync_source_ops`, and registers a parentless clock. Runtime interactions are simple: rate determination only enforces the cap, `set_rate()` stores the new rate, and `recalc_rate()` reports the stored value back to CCF.

## Dependencies
- CCF registration APIs.
- Shared Tegra clock structure definitions from `clk.h`.
- Heap allocation with `kzalloc`.

## Integration points
- Exported helper `tegra_clk_register_sync_source()` is used by other Tegra clock-description code when constructing audio clock trees.
- The clock has no hardware parent and no MMIO dependency.

## Risks
- Because rate is software-only, it relies entirely on higher-level code honoring the semantics; there is no hardware verification.
- No explicit rounding logic besides the max-rate check, so callers are responsible for using sensible values.

## Test/build signals
- Build signal is successful linkage into the Tegra clock core.
- Runtime validation is that registration succeeds and downstream audio code can set/read the sync source rate through CCF.
