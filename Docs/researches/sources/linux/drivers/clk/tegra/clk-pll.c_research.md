# Research: sources/linux/drivers/clk/tegra/clk-pll.c

## Purpose
Provides the main Tegra PLL implementation layer, covering generic PLLs plus multiple specialized variants such as PLLE, PLLU, PLLC/PLLCX, PLLRE, PLLSS, PLLM/PLLMB, and Tegra114/Tegra210-specific enable paths. It encapsulates register programming, rate calculation, lock sequencing, spread-spectrum handling, and clock registration helpers.

## Important APIs/data structures
- `struct tegra_clk_pll` and `struct tegra_clk_pll_params` from shared headers.
- Core helpers:
  - `clk_pll_wait_for_lock()`
  - `clk_pll_is_enabled()`
  - `_get_table_rate()`
  - `_calc_rate()`
  - `_update_pll_mnp()` / `_get_pll_mnp()`
  - `_program_pll()`
  - `clk_pll_set_rate()`
  - `clk_pll_recalc_rate()`
- Variant-specific paths:
  - `clk_plle_enable()`
  - `clk_pllu_enable()`
  - `clk_pllxc_set_rate()`
  - `clk_pllc_set_rate()`
  - `clk_pllre_set_rate()`
  - `clk_plle_tegra114_enable()`
  - `clk_plle_tegra210_enable()`
- Registration helpers:
  - `_tegra_init_pll()`
  - `_tegra_clk_register_pll()`
  - `tegra_clk_register_pll*()` family

## Control flow
The file’s common path allocates a `tegra_clk_pll`, initializes parameter defaults, and registers a clock with one of several ops tables depending on PLL type. Generic runtime behavior is: check enabled state from hardware, resolve requested rates using fixed tables or calculator callbacks, program M/N/P and auxiliary fields under lock, enable the PLL and wait for lock, then optionally restart spread-spectrum logic. Specialized variants override parts of this sequence for hardware-specific training, IDDQ handling, dynamic ramping, sequencer interactions, or shadow-register initialization. Registration helpers also perform type-specific bootstrap work such as parent validation, clipping VCO minima, choosing default divisors, priming shadow registers, or enabling bypass/fixed flags before calling the common registrar.

## Dependencies
- Core clock framework.
- Shared Tegra clock metadata and helper functions from `clk.h`.
- MMIO access, optional PMC access, delays, and clock-device registration through `tegra_clk_dev_register()`.

## Integration points
- Central constructor library for Tegra SoC clock-description files.
- Interacts with CAR registers and, for some variants, PMC and auxiliary control registers.
- Couples to `clk-device.c` indirectly because many registered PLLs are virtual clock devices whose rates imply power-domain state changes.

## Risks
- This is one of the most hardware-specific and stateful clock files in the tree; subtle mistakes in divider tables, lock sequencing, or variant flags can destabilize core clocks.
- Many registration entry points assume parents are already registered and validate that with `__clk_lookup()`, so init ordering matters.
- Behavior differs significantly across variants; incorrect choice of ops table or flags would misprogram hardware even if the clock registers successfully.

## Test/build signals
- Built unconditionally in the Tegra clock core, with some variant paths compiled only for selected SoCs.
- Runtime signals include successful PLL registration, lock acquisition, correct recalc/set-rate behavior, and stable subsystem operation after reparenting or rate changes.
- No selftests exist here; real validation comes from boot stability, clock-tree inspection, and functioning peripherals or CPU domains driven by these PLLs.
