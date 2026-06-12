# Research: sources/linux/drivers/clk/tegra/clk-super.c

## Purpose
Provides reusable Tegra “super clock” implementations for CAR registers that store separate source selections for run/idle CPU states and optionally include a fractional divider stage. It serves as the generic backend for higher-level CPU/system super-clock registration code.

## Important APIs/Data Structures
- `struct tegra_clk_super_mux`: shared clock object carrying the burst-policy register, mux width, optional divider state, PLLX/div2 indices, flags, and lock.
- `tegra_clk_super_mux_ops`: mux-only ops for super clocks that can change parent but not expose a divider-controlled rate.
- `tegra_clk_super_ops`: full ops for super clocks with a fractional divider at `reg + 4`.
- `tegra_clk_register_super_mux(...)`: registers a mux-only super clock.
- `tegra_clk_register_super_clk(...)`: registers a super clock plus fractional divider.
- Flag-sensitive behavior:
  - `TEGRA_DIVIDER_2`: models LP-clock PLLX/2 behavior through `SUPER_LP_DIV2_BYPASS`.
  - `TEGRA210_CPU_CLK`: enables `tegra_clk_set_pllp_out_cpu(true/false)` around CPU parent switches to PLLP branches.

## Control Flow
- `clk_super_get_parent()` reads the super-clock register, selects the active source field based on current state (`IDLE` vs `RUN`), and remaps PLLX to the synthetic div2 index if LP divide-by-2 bypass is disabled.
- `clk_super_set_parent()` optionally takes the lock, validates state, handles the special LP-mode PLLX/direct-vs-div2 toggle, enables PLLP CPU branches before selecting PLLP parents on Tegra210, writes the new source, delays 2 microseconds, and disables unused PLLP branches afterward.
- `clk_super_determine_rate()`, `clk_super_recalc_rate()`, and `clk_super_set_rate()` delegate to the embedded fractional divider ops after rebinding the child `frac_div.hw` to the parent `clk_hw`.
- Restore paths replay divider context first for full super clocks, then restore the selected parent.
- Registration functions allocate `struct tegra_clk_super_mux`, populate `clk_init_data`, set mux/divider geometry, and register with either `tegra_clk_dev_register()` or `clk_register()`.

## Dependencies
- Linux CCF and MMIO helpers.
- Tegra-private helpers from `clk.h`, especially `tegra_clk_frac_div_ops` and `tegra_clk_set_pllp_out_cpu()`.
- Caller-supplied spinlock for shared CAR register protection.

## Integration Points
- Called by SoC-specific clock init files such as Tegra114/Tegra124/Tegra210 super-clock setup.
- Supplies the generic mechanics reused by specialized CPU-clock wrappers like `clk-tegra-super-cclk.c`.
- Operates on CAR burst-policy registers whose parent lists are defined by SoC-specific files.

## Risks
- `BUG_ON()` is used if the hardware super-clock state is not `RUN` or `IDLE`; unexpected state encodings become fatal.
- Switching between PLLX direct and divided-by-2 is intentionally constrained; callers that attempt direct toggling while already on a PLLX-derived source get `-EINVAL`.
- Tegra210 PLLP CPU branch gating is tightly coupled to correct parent indices (`4` and `5` in this file); mismatched parent tables in callers would mis-handle branch enablement.
- Divider restore assumes the embedded divider register layout is always at `reg + 4`.

## Test/Build Signals
- No dedicated unit tests; runtime correctness is implied by successful CPU/system clock reparenting and resumed context.
- `WARN_ON()` catches invalid parent index retrieval during restore; `BUG_ON()` catches invalid state encoding earlier.
- Build success requires shared Tegra clock infrastructure exposing `struct tegra_clk_super_mux` and fractional-divider ops.
