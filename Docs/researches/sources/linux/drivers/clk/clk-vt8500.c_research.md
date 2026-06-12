# Research: sources/linux/drivers/clk/clk-vt8500.c

## Purpose
This file implements early-boot clock providers for VIA/Wondermedia SoCs using `CLK_OF_DECLARE`. It supports two broad classes of clocks: simple gated/divided device clocks backed by PMC registers and PLL clocks whose programming model varies by SoC family (`VT8500`, `WM8650`, `WM8750`, `WM8850`).

## Important APIs and Data Structures
- `struct clk_device`: wraps a gate/divider clock with enable register, divider register, masks, and a shared spinlock.
- `struct clk_pll`: wraps a PLL register, SoC-specific PLL type, and shared lock.
- Global state:
  - `pmc_base` is lazily mapped once from `"via,vt8500-pmc"` or the legacy hardcoded base.
  - `_lock` serializes all PMC-backed clock changes.
- Gate/divider clock ops:
  - `vt8500_dclk_enable`, `vt8500_dclk_disable`, `vt8500_dclk_is_enabled`
  - `vt8500_dclk_recalc_rate`, `vt8500_dclk_determine_rate`, `vt8500_dclk_set_rate`
- PLL helper families:
  - `vt8500_find_pll_bits`
  - `wm8650_find_pll_bits`
  - `wm8750_find_pll_bits` plus `wm8750_get_filter`
  - `wm8850_find_pll_bits`
- PLL ops are shared through `vtwm_pll_ops`, with rate interpretation switching on `pll->type`.

## Control Flow
- The file does not use a platform or I2C driver. Registration happens during OF clock-provider discovery via `CLK_OF_DECLARE`.
- Device clock path:
  1. `vtwm_device_clk_init()` maps PMC base if needed.
  2. It reads `enable-reg`/`enable-bit` and `divisor-reg`/`divisor-mask` from the node.
  3. Based on which properties exist, it selects gate-only, divider-only, or gate+divider ops.
  4. It registers a `clk_hw` and publishes it via `of_clk_add_hw_provider()`.
- Device clock runtime behavior:
  - Enable/disable flips bits in PMC enable registers under `_lock`.
  - Divider writes wait for PMC not-busy before and after programming.
  - SD/MMC clocks have a special divisor encoding where bit 5 enables a fixed /64 predivider.
- PLL path:
  1. `vtwm_pll_clk_init()` reads the node’s `reg` offset, maps PMC base if needed, allocates a `clk_pll`, and registers it.
  2. Wrapper declarations (`vt8500_pll_init`, `wm8650_pll_init`, `wm8750_pll_init`, `wm8850_pll_init`) bind compatible strings to specific PLL encodings.
  3. `vtwm_pll_determine_rate()` and `vtwm_pll_set_rate()` dispatch to the SoC-specific search routine, then encode and write the chosen bitfields.
  4. `vtwm_pll_recalc_rate()` decodes the hardware register back into a frequency using type-specific macros.

## Dependencies
- OF clock-provider infrastructure via `CLK_OF_DECLARE`.
- MMIO register access through `readl`, `writel`, `of_iomap`, and `ioremap`.
- Linux common clock framework and `clkdev` lookup registration.
- Spinlocks and busy-waiting against the PMC busy bits.

## Integration Points
- Device tree drives almost everything:
  - compat strings choose the initialization path
  - `enable-*`, `divisor-*`, `reg`, and `clock-output-names` define each exported clock
  - parent names come from standard OF clock phandles
- `clk_hw_register_clkdev()` creates legacy lookup aliases in addition to OF provider registration.
- This code is meant for early SoC clock bring-up rather than hot-pluggable device probing.

## Risks
- `pmc_base` and `_lock` are global singletons, so the file assumes a single PMC block and coarse global serialization.
- `vt8500_pmc_wait_busy()` spins indefinitely; if hardware wedges, the CPU can stall in a tight loop.
- Several init error paths leak allocated clock objects or mapped regions because these are early boot one-shot paths with minimal cleanup.
- PLL search strategies vary in sophistication: some warn and approximate, some brute-force, and some reject wide ranges. Requested rates may be silently rounded downward or to the nearest supported configuration.
- `vtwm_pll_determine_rate()` writes `req->rate = ret` on error, which folds a negative error code into the rate field before returning success to the caller; that is an odd interface smell even if callers often ignore the intermediate value.

## Test/Build Signals
- Build-time integration is visible through `CLK_OF_DECLARE(...)` entries for all supported compatibles.
- There are no module entry points, runtime PM hooks, or test scaffolds in this file.
- Error and warning logs provide the main validation signals: out-of-range PLL requests, impossible rates, and invalid DT clock descriptions.
- The use of `clk_hw_register()`, `of_clk_add_hw_provider()`, and `clk_hw_register_clkdev()` indicates that successful boot-time registration is the primary expected proof of correctness.
