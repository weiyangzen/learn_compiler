# Research: sources/linux/drivers/clk/samsung/clk-pll.c

## Purpose
This file is Samsung's generic PLL implementation layer for the common clock framework. It converts SoC-specific `enum samsung_pll_type` selections and optional rate tables into concrete `clk_ops` instances that can recalculate, round, enable, disable, and sometimes retune many Samsung PLL variants.

## Important APIs/Data Structures
- `struct samsung_clk_pll` stores the CCF-facing `clk_hw`, MMIO pointers for lock/control registers, enable/lock bit positions, PLL type, and a copied rate table.
- `samsung_get_pll_settings()` and `samsung_pll_determine_rate()` provide table lookup and descending-rate selection logic used by retunable PLLs.
- The file defines many variant-specific `clk_ops`, including families such as `samsung_pll35xx_clk_ops`, `samsung_pll46xx_clk_ops`, `samsung_pll1031x_clk_ops`, and `samsung_a9fraco_clk_ops`.
- `_samsung_clk_register_pll()` is the central constructor that maps a `struct samsung_pll_clock` description to one of those `clk_ops`, wires register addresses, and registers the clock with CCF.

## Control Flow
Initialization enters through `samsung_clk_register_pll()`, which iterates the supplied PLL descriptors and delegates to `_samsung_clk_register_pll()`. Registration chooses the `clk_ops` by `pll_clk->type`, copies any static rate table, stores register addresses relative to the provider base, and finally calls `clk_hw_register()`.

At runtime, `recalc_rate` paths read PLL control registers and reconstruct output frequency from encoded M/P/S/K-style fields. `set_rate` paths first find an exact table entry, optionally update only the S divider when M/P/K are unchanged, otherwise program lock time, rewrite the relevant control words, and wait for lock using `samsung_pll_lock_wait()`. Some PLLs also switch mux/bypass state around retuning, especially `pll_a9fraco`.

## Dependencies
- Linux CCF headers and helpers from `<linux/clk-provider.h>`.
- MMIO accessors from `<linux/io.h>` and polling support from `<linux/iopoll.h>`.
- Samsung provider metadata from local `clk.h` and rate-table/type definitions from `clk-pll.h`.

## Integration Points
- Consumes `struct samsung_pll_clock` arrays declared by SoC files such as `clk-s3c64xx.c` and `clk-s5pv210.c`.
- Publishes registered `clk_hw` objects back into the owning `struct samsung_clk_provider` with `samsung_clk_add_lookup()`.
- Exposes the behavioral contract used by the broader Samsung CMU helpers in `clk.c`.

## Risks
- The implementation assumes rate tables are sorted in descending order; `determine_rate` silently depends on that contract.
- Most `set_rate` paths require exact table matches, so incomplete tables make clocks effectively read-only.
- Lock timing and register bit layouts are highly type-specific; a mismatched `enum samsung_pll_type` would produce incorrect frequencies or stuck lock polling.
- The code duplicates many family-specific formulas, which increases maintenance risk when new Samsung PLL variants are added.

## Test/Build Signals
- Build-time coverage comes from the many `clk_ops` definitions and the compile-time use of `struct samsung_pll_clock` descriptors from SoC drivers.
- Runtime health signals are limited to registration failures and `"Could not lock PLL"` / invalid-rate log messages.
- There are no self-tests here; confidence depends on DT wiring, correct rate tables, and observed clock bring-up on Samsung platforms.
