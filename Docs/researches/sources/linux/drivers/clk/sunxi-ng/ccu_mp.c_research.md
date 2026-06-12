# Research: sources/linux/drivers/clk/sunxi-ng/ccu_mp.c

## Purpose
This file implements `clk_ops` for M/P divider clocks in the SUNXI CCU framework, including parent-aware rate search, dual-divider variants, fixed post-dividers, and MMC timing-mode aware wrappers.

## Important APIs/Data Structures
- `ccu_mp_find_best()` searches `parent / p / m` combinations without parent-rate changes.
- `ccu_mp_find_best_with_parent_adj()` explores parent-rate adjustments when the parent can retune.
- `ccu_mp_recalc_rate()`, `determine_rate()`, and `set_rate()` implement the main M/P clock behavior.
- `ccu_mp_mmc_recalc_rate()`, `determine_rate()`, and `set_rate()` wrap the base behavior to account for `CCU_MMC_NEW_TIMING_MODE`.
- `ccu_mp_ops` and `ccu_mp_mmc_ops` are the exported `clk_ops`.

## Control Flow
- Divider enumeration distinguishes between shift-style P fields and arithmetic dual-divider fields through `CCU_FEATURE_DUAL_DIV`.
- Determine-rate paths first incorporate mux predivision and optional fixed post-dividers, then either search locally or ask the parent to retune.
- Set-rate recomputes the best `m` and `p`, then writes both fields under the shared lock.
- MMC wrapper ops double requested rates or halve reported rates when new timing mode is active.

## Dependencies
- Linux clock-provider and MMIO helpers.
- Local gate and MP metadata headers.
- Indirect dependence on mux helper logic for parent selection and predivider application.

## Integration Points
- Used by many SoC-specific module clocks and by MMC clocks that need timing-mode semantics.
- Cooperates with `ccu_mmc_timing.c`, which toggles the bit interpreted by the MMC wrapper ops.

## Risks
- The search code prefers the best rate not exceeding the target unless closest-rate behavior is modeled elsewhere, so callers expecting over-target rounding can be surprised.
- Parent-rate adjustable paths depend on `clk_hw_round_rate()` behavior of upstream providers.
- MMC mode changes alter effective output rates without changing register divider fields, which can be easy to misunderstand during debugging.

## Test/Build Signals
- Build signal is exported `ccu_mp_ops` and `ccu_mp_mmc_ops`.
- Runtime signals are correct M/P rates, proper parent interaction, and expected halving behavior in new MMC timing mode.
