# Research: sources/linux/drivers/clk/meson/clk-pll.c

## Purpose
Supplies the generic Meson PLL implementation used across many SoC clock controllers. It handles rate calculation, table/range-based parameter search, optional fractional tuning, initialization scripts, enable/disable and lock sequencing, and a special PCIe PLL enable path.

## Important APIs/Data Structures
- `struct meson_clk_pll_data`: per-instance description of control bits, parameter fields, optional fractional field, init script, parameter tables or ranges, and feature flags.
- `__pll_params_to_rate()` and `__pll_params_with_frac()`: forward and inverse math for integer and fractional PLL programming.
- `meson_clk_get_pll_settings()`: searches either a parameter table or a multiplier range to find the best `m`/`n` pair.
- `meson_clk_pll_wait_lock()`: polls the lock bit with a 100 ms timeout.
- `meson_clk_pll_init()`, `meson_clk_pll_enable()`, `meson_clk_pll_disable()`, `meson_clk_pll_set_rate()`: lifecycle and programming paths.
- Exported ops tables: `meson_clk_pll_ops`, `meson_clk_pll_ro_ops`, `meson_clk_pcie_pll_ops`.

## Control Flow
1. `init` resolves the regmap and optionally applies a caller-provided register sequence, honoring `CLK_MESON_PLL_NOINIT_ENABLED` to avoid glitching bootloader-enabled PLLs.
2. `recalc_rate` reads `n`, `m`, and optionally `frac`, returning zero if `n` is invalid.
3. `determine_rate` searches the allowed table/range space for the best integer solution, then optionally refines it with the fractional field.
4. `enable` asserts reset if present, enables the PLL, releases reset, optionally runs newer self-adaptation and lock-detect sequences, then waits for lock.
5. `set_rate` optionally disables a running PLL, writes new parameters, re-enables it, and on failure attempts to restore the old rate.
6. The PCIe variant reuses most logic but overrides enable handling with repeated init-and-lock attempts and does not expose `set_rate`.

## Dependencies
- Linux clock framework, delay helpers, math helpers, and regmap-backed Meson field access.
- Register-description metadata from `clk-pll.h`.
- Shared regmap wrapper from `clk-regmap.h`.

## Integration Points
- This is the core PLL engine used by SoC topology files such as `c3-pll.c` and `g12a.c`.
- Exported symbols live in the `CLK_MESON` namespace and are referenced from `clk_init_data` structures.
- Supports multiple hardware description styles: pure table-driven PLLs, range-constrained PLLs, fractional PLLs, and PCIe-specialized PLLs.

## Risks
- The restore-on-failure path in `meson_clk_pll_set_rate()` contains an explicit FIXME noting the recursive recovery hack may be unsafe.
- PLL lock sequencing is hardware sensitive; wrong init scripts or incorrect applicability flags can leave clocks unlocked or unstable.
- Fractional rounding behavior depends on flags and field applicability, so subtle configuration differences change the chosen rate.
- Because these PLLs often feed CPU, display, PCIe, or major bus clocks, failures are system-wide rather than peripheral-local.

## Test/Build Signals
- Build signals are successful export of three ops tables and compilation of both integer and fractional paths.
- Runtime validation centers on stable lock acquisition, correct rounded rates, and successful consumer operation for PLL-fed subsystems.
- Failures show up as timeout during lock polling, unstable downstream clocks, or inability to reprogram rates without boot regressions.
