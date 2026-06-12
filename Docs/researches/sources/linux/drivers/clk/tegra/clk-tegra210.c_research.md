# Research: sources/linux/drivers/clk/tegra/clk-tegra210.c

## Purpose
This file is the main Tegra210 CAR implementation. It defines the SoC-specific PLL parameters and rate tables, registers Tegra210 clocks, exposes reset extensions and helper exports for other subsystems, installs suspend/resume handling, and wires in MBIST and EMC-related workarounds that are specific to this hardware generation.

## Important APIs/Data Structures
- `tegra210_clock_init(struct device_node *np)`: main OF-declared initializer for the Tegra210 CAR block.
- `tegra210_pll_init()`, `tegra210_periph_clk_init()`: large helper stages that register PLLs, derived outputs, gates, muxes, EMC, and peripheral clocks.
- `init_table[]` and `tegra210_clock_apply_init_table()`: deferred initial parent/rate/enable programming applied through the shared `arch_initcall` hook in `clk.c`.
- `struct tegra_cpu_car_ops tegra210_cpu_car_ops`: Tegra210 CPU CAR callbacks.
- `struct syscore tegra_clk_syscore` with suspend/resume ops: restores oscillator, peripheral, and PLL context across system sleep.
- `struct tegra210_domain_mbist_war tegra210_pg_mbist_war[]`: per-power-domain data used to apply MBIST workarounds.
- Exported helper APIs:
  - `tegra210_plle_hw_sequence_is_enabled()`
  - `tegra210_plle_hw_sequence_start()`
  - `tegra210_xusb_pll_hw_control_enable()`
  - `tegra210_xusb_pll_hw_sequence_start()`
  - `tegra210_sata_pll_hw_control_enable()`
  - `tegra210_sata_pll_hw_sequence_start()`
  - `tegra210_set_sata_pll_seq_sw()`
  - `tegra210_clk_emc_dll_enable()`
  - `tegra210_clk_emc_dll_update_setting()`
  - `tegra210_clk_emc_update_setting()`
  - `tegra210_put_utmipll_in_iddq()`
  - `tegra210_put_utmipll_out_iddq()`
- Special reset callbacks: `tegra210_reset_assert()` / `tegra210_reset_deassert()` for DFLL DVCO and ADSP reset lines beyond the generic peripheral-reset banks.

## Control Flow
- `tegra210_clock_init()` is invoked by `CLK_OF_DECLARE(tegra210, "nvidia,tegra210-car", ...)`.
- Initialization sequence:
  1. Map CAR and PMC registers, then extra APE/DISPA/VIC windows used by MBIST workarounds.
  2. Allocate the global clock array with `tegra_clk_init()`.
  3. Derive oscillator and `pll_ref` clocks through `tegra_osc_clk_init()`, using `SPARE_REG0` to compute the `clk_m` divisor.
  4. Register fixed clocks, then all Tegra210 PLLs and outputs in `tegra210_pll_init()`.
  5. Register peripheral and bus clocks in `tegra210_periph_clk_init()`, including `emc` via `tegra210_clk_register_emc(np, clk_base)`.
  6. Register audio PLL consumers through `tegra_audio_clk_init()`.
  7. Force a PLLD configuration bit so DSIA/DSIB source only from PLLD.
  8. Assign `tegra_clk_apply_init_table = tegra210_clock_apply_init_table`, allowing shared `arch_initcall(tegra_clocks_apply_init_table)` from `clk.c` to apply the Tegra210 defaults later.
  9. Register generation-5 super-clock support, special resets, OF clock provider, debug/dev clkdev aliases, MBIST clock metadata, CPU CAR ops, and syscore suspend/resume hooks.
- Runtime helper exports manage hardware sequencing for PLLE, XUSB PLLs, SATA PLLs, EMC DLL programming, and UTMIPLL IDDQ transitions. These helpers are intended for sibling drivers rather than generic CCF consumers.
- Power-management path:
  - `tegra210_clk_suspend()` saves CAR context with `clk_save_context()`, captures bootloader-configured miscellaneous registers, and snapshots peripheral enable/reset state via `tegra_clk_periph_suspend()`.
  - `tegra210_clk_resume()` restores oscillator state, rewrites saved misc registers, temporarily enables all valid peripheral clocks to avoid glitches during rate/source restore, reinitializes PLLU, restores generic clock context, and finally reapplies saved peripheral states with `tegra_clk_periph_resume()`.
- MBIST handling:
  - Per-domain workaround functions toggle level-2 gate overrides or peripheral-side registers for VENC, DISP, VIC, and APE domains.
  - `tegra210_mbist_clk_init()` converts clk-id lists into `clk_bulk_data` arrays used later by MBIST handling code.

## Dependencies
- Shared Tegra framework helpers from `clk.h` / `clk-id.h`, including `tegra_clk_init()`, `tegra_add_of_provider()`, `tegra_register_devclks()`, `tegra_init_special_resets()`, `tegra_super_clk_gen5_init()`, `clk_save_context()`, and `clk_restore_context()`.
- Linux CCF registration APIs and DT/MMIO infrastructure.
- PMC integration through the `"nvidia,tegra210-pmc"` node.
- Tegra EMC clock support from `clk-tegra210-emc.c`.
- Extra non-CAR MMIO ranges for APE, DISP, and VIC workaround logic.
- System suspend framework via `register_syscore()`.

## Integration Points
- Provides the `"nvidia,tegra210-car"` DT clock provider for the SoC.
- Exposes multiple GPL symbols consumed by USB, SATA, EMC, and PHY-adjacent Tegra drivers that must manipulate CAR sequencing directly.
- Extends the generic reset controller with Tegra210-specific reset IDs through `tegra_init_special_resets()`.
- Supplies Tegra210-specific CPU CAR hooks for power-management and bring-up code.
- Relies on the shared Tegra `arch_initcall` mechanism in `clk.c` to apply the SoC init table after registration.

## Risks
- This file combines clock registration, reset semantics, silicon workarounds, and PM restore paths, so regressions can affect unrelated subsystems such as USB, SATA, EMC, or power-gated multimedia blocks.
- Several setup paths depend on bootloader-programmed defaults; helper functions like `pllcx_check_defaults()`, `pllp_check_defaults()`, and related setters warn when hardware deviates from expected reset state.
- Multiple exported helpers mutate hardware sequencing bits directly, which creates coupling with external drivers and increases the chance of ordering bugs.
- Initialization maps several auxiliary MMIO regions; failures there abort portions of Tegra210-specific functionality even if core CAR mapping succeeds.
- Suspend/resume assumes all valid peripheral clocks can be force-enabled briefly during restore, which is hardware-guided but still sensitive to future integration changes.

## Test/Build Signals
- Registration markers include `CLK_OF_DECLARE(...)`, `register_syscore(&tegra_clk_syscore)`, and the deferred `tegra_clk_apply_init_table` handoff to the shared `arch_initcall`.
- `EXPORT_SYMBOL_GPL(...)` on many helpers indicates intended cross-driver runtime exercise rather than isolated compilation-only coverage.
- `CONFIG_PM_SLEEP` gates a substantial suspend/resume path, so PM-enabled builds cover additional logic.
- The file includes abundant `pr_err()`, `pr_warn()`, `WARN_ON()`, and `WARN()` diagnostics around unexpected boot state and resource failures.
- There are no self-tests; practical validation depends on booting Tegra210 hardware with clocks, resets, EMC, USB, SATA, and suspend/resume all exercised.
