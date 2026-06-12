# Research: sources/linux/drivers/clk/ti/clockdomain.c

## Purpose
This file connects TI clocks to OMAP clockdomains. It looks up clockdomain objects for registered `clk_hw_omap` clocks, manages clockdomain usecounts for clocks that need explicit clockdomain control, and parses DT `ti,clockdomain` nodes to associate clockdomain names with clocks after all clocks have been registered.

## Important APIs/data structures
- `omap2_clkops_enable_clkdm()` / `omap2_clkops_disable_clkdm()`: explicit clockdomain reference counting wrappers.
- `omap2_init_clk_clkdm()`: resolves `clkdm_name` into a `struct clockdomain *` via low-level lookup.
- `of_ti_clockdomain_setup()`: assigns a DT node’s name to each listed clock’s `clkdm_name`.
- `ti_dt_clockdomains_setup()`: scans all `ti,clockdomain` nodes and applies them.
- Uses `clk->clkdm` and `clk->clkdm_name` fields inside `struct clk_hw_omap`.

## Control flow
Some clocks call `omap2_init_clk_clkdm()` during registration. That uses `ti_clk_ll_ops->clkdm_lookup()` to populate the runtime pointer if `clkdm_name` is already known.

If DT provides explicit clockdomain nodes, `ti_dt_clockdomains_setup()` runs later and walks each listed clock. It resolves the clock, confirms it is an OMAP-style clock with `omap2_clk_is_hw_omap()`, writes `clkdm_name`, and calls `omap2_init_clk_clkdm()` again.

Clock implementations that do not use the default enable path can then call `omap2_clkops_enable_clkdm()` / `omap2_clkops_disable_clkdm()` directly.

## Dependencies
- `ti_clk_ll_ops` clockdomain hooks (`clkdm_lookup`, `clkdm_clk_enable`, `clkdm_clk_disable`).
- Global OMAP clock list tracking from `clk.c`.
- `clock.h` shared declarations.

## Integration points
- `gate.c` exposes a `clkdm` gate ops variant that uses these enable/disable helpers.
- The default gate path in `clkt_dflt.c` also uses `clk->clkdm` if populated.
- DT clockdomain nodes are only meaningful after the referenced clocks are already registered.

## Risks
- If a clock is not an OMAP-style clock, DT clockdomain association is skipped with a warning.
- Clockdomain control can be globally disabled by feature flags, in which case the functions log errors/warnings but continue.
- The setup order matters: calling `ti_dt_clockdomains_setup()` too early leaves clocks unassociated.

## Test/build signals
- Build signal: this file exports clockdomain helper symbols used across TI gate and interface code.
- Runtime signal: successful association is mostly visible through absence of `no clkdm set ?!` errors.
- Runtime signal: DT `ti,clockdomain` nodes should result in clockdomain-aware enable/disable behavior for listed clocks.
