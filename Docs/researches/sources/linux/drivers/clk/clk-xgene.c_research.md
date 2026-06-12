# Research: sources/linux/drivers/clk/clk-xgene.c

## Purpose
This file implements several Open Firmware clock-provider entry points for AppliedMicro X-Gene systems. It covers PLL clocks, PMD fractional divider clocks, and generic device clocks that can gate resets, enable bits, and optional divider registers through MMIO.

## Important APIs and Data Structures
- `struct xgene_clk_pll`: PLL clock wrapper with register base, PLL type (`PCP` or `SOC`), version, and shared lock.
- `struct xgene_clk_pmd`: fractional scale clock with register field geometry, denominator, inversion flag, and lock.
- `struct xgene_dev_parameters`: device-clock description parsed from DT, including CSR register mappings, enable/reset masks, and optional divider layout.
- `struct xgene_clk`: generic gate/reset/divider clock that owns `xgene_dev_parameters`.
- Registration helpers:
  - `xgene_register_clk_pll()`
  - `xgene_register_clk_pmd()`
  - `xgene_register_clk()`
- Runtime ops:
  - PLLs only implement `is_enabled` and `recalc_rate`.
  - PMD clocks implement `recalc_rate`, `determine_rate`, and `set_rate`.
  - Generic device clocks implement enable/disable/status plus optional divider rate control.

## Control Flow
- This is another `CLK_OF_DECLARE`-based early clock file rather than a probe-driven module.
- PLL flow:
  1. `xgene_socpllclk_init()` / `xgene_pcppllclk_init()` call `xgene_pllclk_init()`.
  2. The init function maps registers, infers PLL version from the compatible string, registers the PLL clock, and adds both OF provider and `clkdev` lookup entries.
  3. `xgene_clk_pll_recalc_rate()` decodes the register differently for v1 and v2 hardware and for PCP vs SOC PLL types.
- PMD flow:
  1. `xgene_pmdclk_init()` maps the resource, chooses a fixed 3-bit denominator and inverted scaling convention, registers the clock, and exports it as an OF provider.
  2. Rate math interprets the field as either `scale+1` or `denom-scale`, depending on flags.
- Generic device-clock flow:
  1. `xgene_devclk_init()` parses up to two MMIO resources named for CSR and divider use.
  2. It loads optional offsets, masks, divider width, and divider shift from DT, falling back to built-in defaults.
  3. It registers a clock and publishes it as an OF provider.
  4. `xgene_clk_enable()` first enables the clock bit, then releases CSR reset; `xgene_clk_disable()` performs the reverse order.
  5. Rate calculation divides the parent by the register-programmed divider when a divider register exists, otherwise the parent rate passes through unchanged.

## Dependencies
- OF clock-provider framework through multiple `CLK_OF_DECLARE` hooks.
- MMIO access helpers (`of_iomap`, `of_address_to_resource`, `readl_relaxed`, `writel_relaxed`).
- Common clock framework and `clkdev`.
- Shared spinlock `clk_lock` for serialized register updates.

## Integration Points
- Supported compatible strings include:
  - `apm,xgene-socpll-clock`
  - `apm,xgene-pcppll-clock`
  - `apm,xgene-pmd-clock`
  - `apm,xgene-socpll-v2-clock`
  - `apm,xgene-pcppll-v2-clock`
  - `apm,xgene-device-clock`
- DT properties drive register layout and control semantics for device clocks: `csr-offset`, `csr-mask`, `enable-offset`, `enable-mask`, `divider-offset`, `divider-width`, and `divider-shift`.
- Each registered clock is also exported through `clk_register_clkdev()`, supporting legacy lookup users alongside OF consumers.

## Risks
- The file uses raw OF/MMIO init paths with manual allocation and mapping, so cleanup is limited and error paths can leak resources in early boot scenarios.
- `xgene_clk_recalc_rate()` divides by the raw divider field without checking for zero. A zero-valued hardware field would be catastrophic.
- `xgene_clk_set_rate()` and `xgene_clk_determine_rate()` round divisors down using integer division, so achieved rates can be materially lower than requested.
- Some helper registration functions return `NULL` on error after an `IS_ERR()` failure path instead of propagating the exact error pointer, which weakens diagnostics.
- PLLs are read-only from Linux’s perspective; if software expects to tune them, this file will not provide that functionality.

## Test/Build Signals
- Build integration is entirely through `CLK_OF_DECLARE(...)` entries, not through module probe callbacks.
- The code emits `pr_err`/`pr_debug` diagnostics for resource parsing, registration failures, and live register values during enable/rate operations.
- There are no dedicated tests or sanity-check routines in the file; successful OF registration and sensible MMIO-backed clock behavior are the effective validation signals.
- The presence of both OF providers and `clkdev` aliases suggests compatibility with both DT-native and older lookup-based consumers, which is an important integration expectation during bring-up.
