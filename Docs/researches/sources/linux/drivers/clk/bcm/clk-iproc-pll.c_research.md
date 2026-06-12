# Research: sources/linux/drivers/clk/bcm/clk-iproc-pll.c

## Purpose
Implements the Broadcom iProc PLL core and its derived leaf clocks for the common clock framework. The file owns PLL power, reset, lock polling, rate calculation, divider programming, and DT-backed registration for one PLL provider plus its channel clocks.

## Important APIs/Data Structures
- `struct iproc_pll`: runtime state with mapped bases for control, status, power, and ASIU gating.
- `struct iproc_clk`: wraps either the PLL root clock or a derived channel clock.
- `struct iproc_pll_vco_param`: VCO target rate plus `ndiv_int`, `ndiv_frac`, and `pdiv`.
- `iproc_pll_clk_setup()`: exported setup entry point used by SoC-specific files.
- `iproc_pll_ops` and `iproc_clk_ops`: CCF operations for root PLL and leaf clocks.
- Helpers such as `pll_calc_param()`, `pll_wait_for_lock()`, `pll_set_rate()`, and `iproc_pll_sw_cfg()`.

## Control Flow
`iproc_pll_clk_setup()` maps DT resources, builds one root `clk_hw` plus `num_clks - 1` leaf clocks, optionally enables software override, registers them, and installs an `of_clk_hw_onecell` provider. Rate changes flow through `iproc_pll_set_rate()`: either choose a table entry or compute parameters dynamically, power up the PLL, optionally short-circuit fractional-only updates, otherwise assert reset, enter user mode if required, program VCO/NDIV/PDIV fields, release reset with computed Ki/Kp/Ka, and poll for lock. Leaf clock rate changes only rewrite MDIV fields. Recalc paths read live register state and synthesize the effective PLL or channel rate.

## Dependencies
- Linux CCF headers and `clk_hw_register()`.
- MMIO access via `readl()/writel()` and DT mapping via `of_iomap()`.
- Layout/flag definitions from `clk-iproc.h`.
- Delay and division helpers for lock polling and fractional math.

## Integration Points
- Called by Broadcom SoC description files such as `clk-ns2.c`, `clk-nsp.c`, and `clk-sr.c`.
- Exposes DT clock providers through `of_clk_add_hw_provider()`.
- Interprets multiple hardware variants through `IPROC_CLK_*` flags rather than separate driver bodies.

## Risks
- The setup path indexes output names and clock descriptors positionally; mismatches between DT names and `clk_ctrl[]` layout would silently mis-wire clocks.
- Fractional-only updates assume the PLL is already locked and that integer/pdiv state matches the requested VCO.
- Multiple flag combinations alter reset polarity, status base selection, power semantics, and software override, so wrong table data can corrupt programming order.
- Error unwinding depends on partially initialized mappings and registrations.

## Test/Build Signals
- No self-tests or debugfs hooks appear here.
- Build/use signal is indirect: the file exports `iproc_pll_clk_setup()` and registers clocks only when SoC glue invokes it.
- Runtime health is mostly visible through `pr_err()` lock failures, invalid-rate checks, and registration warnings.
