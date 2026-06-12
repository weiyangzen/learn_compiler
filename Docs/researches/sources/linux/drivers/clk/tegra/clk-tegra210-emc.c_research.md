# Research: sources/linux/drivers/clk/tegra/clk-tegra210-emc.c

## Purpose
This file implements the Tegra210 EMC (external memory controller) clock as a custom common-clock-framework provider. Its job is to model EMC rate selection, mediate parent switching, and coordinate with an external EMC timing provider that knows how to program memory timings safely.

## Important APIs/Data Structures
- `struct tegra210_clk_emc`: per-clock state containing the embedded `clk_hw`, mapped registers, provider pointer, and cached parent handles.
- `struct tegra210_clk_emc_provider`: external provider contract referenced here for `configs`, `num_configs`, `set_rate`, `dev`, and `owner`.
- `struct tegra210_clk_emc_config`: timing/rate records validated and consumed by attach/set-rate logic.
- `tegra210_clk_register_emc(struct device_node *np, void __iomem *regs)`: allocates and registers the `emc` clock with CCF.
- `tegra210_clk_emc_attach(struct clk *clk, struct tegra210_clk_emc_provider *provider)` / `tegra210_clk_emc_detach(struct clk *clk)`: exported attachment lifecycle for the timing provider module.
- Clock ops:
  - `tegra210_clk_emc_get_parent()`
  - `tegra210_clk_emc_recalc_rate()`
  - `tegra210_clk_emc_determine_rate()`
  - `tegra210_clk_emc_set_rate()`

## Control Flow
- `tegra210_clk_register_emc()` registers a clock named `emc` with eight fixed parent names and `CLK_IS_CRITICAL | CLK_GET_RATE_NOCACHE`, reflecting that memory clocking must stay on and be recalculated from live hardware state.
- `tegra210_clk_emc_attach()` is called by the external EMC timing provider after registration:
  1. It pins the provider module with `try_module_get()`.
  2. It validates every timing entry in `provider->configs`.
  3. It checks that divisors are even, that the MC/EMC same-frequency bit matches `config->same_freq`, and that non-PLLM parents already run at the expected source rate.
  4. It records per-config `parent` and `parent_rate` metadata, then stores the provider pointer.
- `determine_rate()` does not calculate arbitrary dividers. It selects the first configured EMC timing at or above the requested rate, or the highest available entry if the request exceeds the table.
- `set_rate()` performs the critical transition sequence:
  1. Choose the timing entry matching the requested rate.
  2. Compare current parent source/rate against the target configuration.
  3. If the parent rate must change but the same parent source would remain selected, flip to an alternate PLLM/PLLMB source to avoid violating CCF assumptions during the transition.
  4. Obtain the actual parent `struct clk *` via name lookup, set its rate if needed, and enable it if it differs from the old parent.
  5. Rewrite the source bits in the EMC config value to reflect the selected transition parent.
  6. Call `provider->set_rate(dev, config)` so the EMC driver programs timing registers atomically.
  7. If the parent changed, reparent the clock and disable the old source.
- `recalc_rate()` deliberately ignores the cached `parent_rate` argument and re-reads the live parent rate because EMC transitions may retune or replace the parent during `->set_rate()`.

## Dependencies
- Linux CCF core: `clk_register()`, `clk_hw_get_parent_by_index()`, `clk_hw_reparent()`, `clk_prepare_enable()`, `clk_disable_unprepare()`, `clk_set_rate()`, `clk_get_rate()`.
- Tegra EMC provider contract declared in Tegra clock headers.
- MMIO access to `CLK_SOURCE_EMC`.
- Module ownership and error reporting through `try_module_get()`, `module_put()`, `dev_err()`, and `WARN_ON()`.

## Integration Points
- Used by `clk-tegra210.c`, which registers this EMC clock during Tegra210 CAR initialization.
- Designed to be attached to a separate EMC timing driver that owns the memory-controller programming sequence.
- Exported symbols `tegra210_clk_emc_attach()` and `tegra210_clk_emc_detach()` are the handshake boundary between generic clock registration and board/SoC-specific DRAM timing code.
- The parent-name set matches the PLL topology exposed by the Tegra210 CAR driver, so the file depends on those clocks being present in the global namespace.

## Risks
- Rate changes rely on external provider correctness; if `provider->set_rate()` mishandles timing programming, this clock layer cannot recover.
- The fallback source-swap logic only handles PLLM/PLLMB pairings. Unsupported same-source transitions trigger `WARN_ON()` and fail.
- Parent lookup is name-based via `__clk_lookup()`, which is simple but depends on unique global clock names and has no local cache.
- Misdescribed timing tables are rejected during attach, but some invalid runtime interactions would surface only when the external provider attempts the switch.

## Test/Build Signals
- Exported symbols `EXPORT_SYMBOL_GPL(tegra210_clk_emc_attach)` and `EXPORT_SYMBOL_GPL(tegra210_clk_emc_detach)` signal that this file is a reusable subsystem interface rather than a standalone platform driver.
- Strong runtime validation exists in `attach()` via `dev_err()` plus `-EINVAL` returns for malformed timing tables.
- `CLK_GET_RATE_NOCACHE` and the custom `recalc_rate()` indicate developers expect live-rate verification instead of trusting CCF cached values.
- No direct unit-test hooks are present; correctness is primarily exercised through integration with the Tegra210 EMC timing driver and real clock transitions.
