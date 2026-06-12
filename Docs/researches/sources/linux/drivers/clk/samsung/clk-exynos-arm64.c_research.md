# Research: sources/linux/drivers/clk/samsung/clk-exynos-arm64.c

## Purpose

This file provides shared CMU registration and power-management support for arm64 Exynos-family Samsung clock drivers. It is infrastructure used by SoC-specific files such as the ARTPEC and Exynos CMU descriptions. Its role is to centralize the common steps around enabling parent bus clocks, forcing manual gate/PLL configuration, registering clock providers, and saving/restoring CMU state across suspend and resume.

## Important APIs and Data Structures

- `struct exynos_arm64_cmu_data`: per-device runtime state used when PM support is enabled. It stores saved register dumps, parent clocks, the main CMU bus clock, and the `samsung_clk_provider` context.
- Register classifiers:
  - `is_gate_reg()`
  - `is_pll_conx_reg()`
  - `is_pll_con1_reg()`
- Registration helpers:
  - `exynos_arm64_register_cmu()`
  - `exynos_arm64_register_cmu_pm()`
- PM helpers:
  - `exynos_arm64_cmu_prepare_pm()`
  - `exynos_arm64_cmu_suspend()`
  - `exynos_arm64_cmu_resume()`
- Initialization helper:
  - `exynos_arm64_init_clocks()`
  This function applies manual PLL and gate settings based on the `samsung_cmu_info` register list.

## Control Flow

`exynos_arm64_register_cmu()` is the simpler path used by init-only or non-PM drivers. It tries to enable the CMU's bus clock, initializes CMU registers into the desired manual/auto-gating mode, and then calls `samsung_cmu_register_one()` to register the domain.

`exynos_arm64_register_cmu_pm()` is the probe-time PM-aware path. It fetches the matched `samsung_cmu_info`, allocates `exynos_arm64_cmu_data`, prepares register-dump buffers and parent clock handles, attempts to enable the CMU bus clock, optionally initializes registers, maps the MMIO resource, creates a `samsung_clk_provider`, enables runtime PM, registers the clocks with `samsung_cmu_register_clocks()`, adds the OF provider, enables dynamic root gating support, and then drops the runtime-PM reference.

`exynos_arm64_init_clocks()` maps the CMU node temporarily and walks the domain's `clk_regs` list. Depending on `samsung_cmu_info` flags, it writes manual mode into PLL control registers or forces gate registers out of hardware auto clock gating.

Suspend/resume use the prepared register-dump arrays. Suspend saves main and sysreg state, temporarily enables parent clocks, restores any suspend-specific register values, disables the parent clocks again, and finally disables the CMU bus clock. Resume re-enables the CMU bus clock and parent clocks, restores the saved main/sysreg register sets, then drops the temporary parent-clock enables.

## Dependencies

- Samsung clock framework internals through `clk-exynos-arm64.h` and the transitive `clk.h` include.
- OF and platform-device infrastructure for node lookup, MMIO mapping, and match data.
- Runtime PM and generic clock APIs.
- `struct samsung_cmu_info` fields such as `clk_regs`, `option_offset`, `manual_plls`, `auto_clock_gate`, `sysreg_clk_regs`, and `suspend_regs`.

## Integration Points

- This file is the common backend for multiple SoC-specific CMU drivers. Those drivers supply `samsung_cmu_info`; this file supplies the registration and PM behavior.
- It interfaces with `samsung_is_auto_capable()`, `samsung_cmu_register_one()`, `samsung_cmu_register_clocks()`, `samsung_clk_init()`, `samsung_clk_save()`, `samsung_clk_restore()`, `samsung_clk_of_add_provider()`, and `samsung_en_dyn_root_clk_gating()`.
- Parent clock names come from `cmu->clk_name` and DT clock phandles. A misdescribed device tree can break bus-clock enablement or PM parent traversal.
- It intentionally tolerates parent-clock enable failures during boot on the assumption that the bootloader may have left the path enabled.

## Risks

- Register classification is range-based. If a future CMU places gates or PLL control registers outside the assumed offset ranges, manual-mode initialization will silently miss them.
- The file writes control bits into registers that the comments note may be documented as reserved in some hardware manuals. This is intentional but brittle.
- PM save/restore correctness depends entirely on the completeness and order of the `clk_regs`, `sysreg_clk_regs`, and `suspend_regs` arrays supplied by SoC-specific files.
- `exynos_arm64_register_cmu_pm()` enables runtime PM before clock registration is complete and relies on the extra usage count to prevent premature suspension; that sequencing is deliberate but easy to misuse if copied incorrectly elsewhere.

## Test/Build Signals

- No dedicated tests are present. Primary build signals are successful compilation against Samsung clock-core interfaces and PM APIs.
- Runtime signals include successful CMU registration, absence of bus-clock enable errors, and successful suspend/resume without lost clock state.
- The code contains direct diagnostics for bus-clock enable failures and fatal behavior for initial MMIO mapping failure in `exynos_arm64_init_clocks()` (`panic()`), making boot logs an important validation surface.
