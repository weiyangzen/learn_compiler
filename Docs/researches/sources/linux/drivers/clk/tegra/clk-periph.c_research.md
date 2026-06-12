# Research: sources/linux/drivers/clk/tegra/clk-periph.c

## Purpose
Builds Tegra peripheral clocks that combine mux, divider, and gate behavior into one logical clock object while delegating each sub-operation to preinitialized sub-blocks inside `struct tegra_clk_periph`.

## Important APIs/data structures
- `struct tegra_clk_periph` from the shared headers, containing embedded mux/divider/gate state.
- Wrapper callbacks:
  - `clk_periph_get_parent()/set_parent()`
  - `clk_periph_recalc_rate()/determine_rate()/set_rate()`
  - `clk_periph_is_enabled()/enable()/disable()/disable_unused()`
  - `clk_periph_restore_context()`
- Registration helpers:
  - `_tegra_clk_register_periph()`
  - `tegra_clk_register_periph()`
  - `tegra_clk_register_periph_nodiv()`
  - `tegra_clk_register_periph_data()`

## Control flow
Registration chooses an ops table based on gate flags (`NO_DIV`, `NO_GATE`), resolves the CAR bank, wires shared sub-structures to the correct MMIO addresses and enable-count storage, then registers the top-level clock. Runtime calls are mostly dispatch wrappers: the top-level clock temporarily binds its embedded mux/divider/gate `clk_hw` objects to the active `struct clk` and forwards the operation to the appropriate sub-ops. Context restore replays divider state first when present, then reapplies the selected parent.

## Dependencies
- Shared Tegra clock definitions and peripheral register-bank lookup.
- CCF mux/divider/gate semantics.
- Per-caller initialization of `struct tegra_clk_periph` contents, including sub-op tables and clock number.

## Integration points
- Central constructor used by many SoC-specific Tegra clock tables.
- Reuses shared gate reference counts through `periph_clk_enb_refcnt`.
- Supports reduced-feature variants without divider or without gate behavior.

## Risks
- The file assumes callers initialized the embedded mux/divider/gate sub-objects and ops correctly; bad setup yields subtle runtime failures.
- `restore_context()` depends on the current parent index remaining meaningful across suspend/resume.
- `NO_DIV` implicitly adds `CLK_SET_RATE_PARENT`, which affects upstream rate propagation and can surprise consumers.

## Test/build signals
- Built as part of the common Tegra clock core.
- Validation comes from successful registration of SoC-defined peripheral clocks and correct mux/divider/gate behavior under CCF operations.
