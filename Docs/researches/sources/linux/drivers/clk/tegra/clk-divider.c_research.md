# Research: sources/linux/drivers/clk/tegra/clk-divider.c

## Purpose
Implements Tegra-specific divider clocks, especially fractional dividers with optional UART and fixed-divider quirks, plus a small memory-controller divider helper.

## Important APIs/data structures
- `struct tegra_clk_frac_div` from the shared Tegra clock headers.
- `get_div()`: computes the raw divider register value via `div_frac_get()`.
- `clk_frac_div_recalc_rate()`, `clk_frac_div_determine_rate()`, `clk_frac_div_set_rate()`: main CCF callbacks.
- `tegra_clk_register_divider()`: exported constructor.
- `tegra_clk_register_mc()`: helper that registers a fixed divider-table MC clock.

## Control flow
Registration allocates a `tegra_clk_frac_div`, fills its register geometry and flags, attaches `tegra_clk_frac_div_ops`, and registers the clock. At runtime, `recalc_rate()` reads the register, handles the UART divider-enable quirk, and computes the fractional output rate from integer and fractional widths. `determine_rate()` and `set_rate()` both use `get_div()` to derive the register value; `set_rate()` writes the field under an optional spinlock and updates UART-enable or fixed-divider override bits when required. `restore_context()` replays the current rate against the current parent rate.

## Dependencies
- Shared Tegra clock definitions from `clk.h`.
- CCF registration and divider helpers.
- MMIO register access and optional spinlocks.

## Integration points
- Used by Tegra peripheral and PLL-output clock constructors that need Tegra-specific divider semantics.
- `tegra_clk_register_mc()` exposes a read-only divider-table clock for the memory controller path.

## Risks
- Divider correctness relies on the external `div_frac_get()` helper and accurate width/frac-width metadata.
- UART behavior is special-cased via `PERIPH_CLK_UART_DIV_ENB`; wrong flags would silently change divisor semantics.
- `get_div()` returns `0` on negative `div_frac_get()` results despite checking `< 0`, which compresses error information and may be misleading.

## Test/build signals
- Built unconditionally in the Tegra clock core.
- Runtime validation is correct divider programming, especially for UART and fixed-divider override cases.
- No selftests; clock-rate inspection and working peripheral timing are the practical checks.
