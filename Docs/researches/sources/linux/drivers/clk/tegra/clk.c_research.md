# Research: sources/linux/drivers/clk/tegra/clk.c

## Purpose
This file provides shared Tegra clock-framework infrastructure used by SoC-specific CAR drivers. It owns the global clock array lifecycle, peripheral reset-controller wiring, suspend/resume save-restore for peripheral bank state, OF clock-provider publication, clkdev alias registration, and a generic init-table application hook.

## Important APIs/Data Structures
- Global shared state:
  - `clks`, `clk_num`: global clock registry for the active Tegra CAR instance.
  - `periph_clk_enb_refcnt`: reference counts for peripheral-gate enable helpers.
  - `periph_banks`, `periph_state_ctx`: bank metadata and suspend context.
  - `struct clk_onecell_data clk_data`: OF provider payload.
- `periph_regs[]`: static description of enable/reset/set/clear registers for banks L/H/U/V/W/X/Y.
- Reset-controller entry points:
  - `tegra_clk_rst_assert()`
  - `tegra_clk_rst_deassert()`
  - `tegra_clk_rst_reset()`
- Clock-framework helpers:
  - `tegra_clk_init()`
  - `tegra_init_dup_clks()`
  - `tegra_init_from_table()`
  - `tegra_add_of_provider()`
  - `tegra_init_special_resets()`
  - `tegra_register_devclks()`
  - `tegra_clk_dev_register()`
  - `get_reg_bank()`
  - `tegra_clk_set_pllp_out_cpu()`
  - `tegra_clk_periph_suspend()` / `tegra_clk_periph_resume()`
- `tegra_clk_apply_init_table` plus `tegra_clocks_apply_init_table()`: shared deferred init hook invoked at `arch_initcall` time.

## Control Flow
- SoC-specific drivers call `tegra_clk_init(regs, num, banks)` first. It stores the CAR base pointer, validates the number of peripheral banks, allocates reference-count and clock arrays, and conditionally allocates suspend context when `CONFIG_PM_SLEEP` is enabled.
- After SoC-specific code populates `clks[]`, it may call:
  - `tegra_init_dup_clks()` to add duplicate clkdev aliases,
  - `tegra_register_devclks()` to publish device/consumer-facing clkdev lookups,
  - `tegra_init_from_table()` to apply default parent/rate/enable programming.
- `tegra_add_of_provider()` finalizes the provider:
  1. Replaces any `NULL` `clks[]` entries with `ERR_PTR(-EINVAL)`.
  2. Emits errors for explicit registration failures.
  3. Publishes the onecell clock provider with `of_clk_add_provider()`.
  4. Registers the reset controller with a reset count of `periph_banks * 32 + num_special_reset`.
- Reset requests go through `tegra_clk_rst_assert()/deassert()/reset()`:
  - banked peripheral IDs write to the standard CAR reset set/clear registers,
  - higher IDs are delegated to `special_reset_assert/deassert`,
  - invalid IDs return `-EINVAL`.
- Suspend/resume support snapshots peripheral enable and reset registers, then restores them with required fence delays to respect hardware propagation timing.
- `tegra_clocks_apply_init_table()` runs at `arch_initcall` time and invokes the SoC-selected function pointer `tegra_clk_apply_init_table` if one was installed.

## Dependencies
- Linux CCF, clkdev, OF, platform-device, runtime-PM, reset-controller, and MMIO APIs.
- Tegra fuse helper `tegra_read_chipid()` is used as an APB flush/read side effect before asserting reset.
- SoC-specific drivers provide the clock population, optional special reset handlers, and optional `tegra_clk_apply_init_table` callback.
- Shared Tegra headers define register offsets, helper structs, and allocation macros such as `kzalloc_objs()`.

## Integration Points
- This is the common substrate used by Tegra20, Tegra30, Tegra210, and likely other Tegra CAR implementations in the same subsystem.
- The special-reset hook lets SoC files extend the generic reset-controller namespace without replacing the shared controller.
- `tegra_clk_dev_register()` bridges clock registration with DT child nodes and runtime-PM-enabled platform devices for clocks that need device context.
- The `arch_initcall` hook allows SoC code to defer initial clock programming until the common framework and registered clocks are ready.

## Risks
- The subsystem depends on global mutable state rather than per-instance objects, which matches Tegra CAR expectations but limits composability and raises coupling between helpers.
- `tegra_add_of_provider()` turns missing clocks into `ERR_PTR(-EINVAL)` placeholders, which keeps the provider complete but can hide the difference between unimplemented and failed registrations unless callers inspect logs.
- Reset assertion always performs the APB read/flush path because the reset layer does not know which IDs need it; this is safe but intentionally broad.
- Suspend/resume restores raw peripheral state arrays, so mismatches between saved context and live hardware assumptions can cause subtle post-resume issues.

## Test/Build Signals
- `arch_initcall(tegra_clocks_apply_init_table)` is the main build-time sequencing hook exported by this file.
- `CONFIG_PM_SLEEP` adds compilation coverage for the peripheral state context and suspend/resume helpers.
- Runtime diagnostics use `pr_err()`, `WARN_ON()`, and standard error returns for invalid clocks or reset IDs.
- The reset controller is registered through `reset_controller_register(&rst_ctlr)`, providing a concrete runtime integration check on Tegra boots even though there are no standalone tests here.
