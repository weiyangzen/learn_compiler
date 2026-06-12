# Research: sources/linux/drivers/clk/sunxi-ng/ccu_nkm.c

## Purpose
This file implements `clk_ops` for SUNXI CCU N/K/M clocks, supporting optional muxed parents, fixed post-dividers, and extra validity constraints on factor combinations.

## Important APIs/Data Structures
- Private `_ccu_nkm` stores the active search-space bounds and results.
- `ccu_nkm_is_valid_rate()` enforces `max_m_n_ratio` and `min_parent_m_ratio` constraints from `struct ccu_nkm`.
- `ccu_nkm_find_best()` searches local N/K/M combinations; `...with_parent_adj()` also retunes the parent.
- `ccu_nkm_ops` exports gate, parent, rate, and recalc operations.

## Control Flow
- Determine-rate delegates parent selection to `ccu_mux_helper_determine_rate()`, which invokes the NKM-specific helper for each parent candidate.
- If the parent can retune, the helper asks `clk_hw_round_rate()` for a better parent rate per factor combination.
- Set-rate recomputes factors for the current parent, writes N/K/M fields under the shared lock, and waits for the configured lock bit.
- Parent get/set are delegated to mux helpers.

## Dependencies
- Linux clock-provider and MMIO helpers.
- Local gate, mux, and NKM metadata headers.

## Integration Points
- Used by SoC-specific CCU clocks whose formulas are `parent * N * K / M`.
- Integrates deeply with the mux helper because parent selection and rate selection are coupled.

## Risks
- Constraint fields such as `max_m_n_ratio` are subtle and easy to misinitialize.
- Parent-adjustable searches can prefer a different parent-rate/factor combination than a reviewer would expect from the register state alone.

## Test/Build Signals
- Build signal is exported `ccu_nkm_ops`.
- Runtime signals are correct parent-aware rate choice, adherence to validity constraints, and successful lock stabilization after writes.
