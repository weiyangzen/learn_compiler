# Research: sources/linux/drivers/clk/samsung/clk-exynos-clkout.c

## Purpose

This file implements the Exynos external clock-output driver. It exposes a single composite clock named `clkout` that lets software select one of many PMU-provided parent clocks and gate the resulting output. The driver is small and specialized: it configures one PMU debug register as a mux-plus-gate clock and publishes that as a onecell provider.

## Important APIs and Data Structures

- `struct exynos_clkout`: per-device state containing:
  - embedded `struct clk_gate` and `struct clk_mux`
  - spinlock
  - PMU register mapping
  - provider node pointer
  - saved suspend value
  - `struct clk_hw_onecell_data`
- `struct exynos_clkout_variant`: currently only carries the mux width mask, distinguishing Exynos4 and Exynos5 PMU layouts.
- `exynos_clkout_match_parent_dev()`: matches against the parent PMU device rather than the clkout device itself, because this child may not have its own DT node.
- `exynos_clkout_probe()` / `exynos_clkout_remove()`: register and remove the composite clock provider.
- PM hooks:
  - `exynos_clkout_suspend()`
  - `exynos_clkout_resume()`

## Control Flow

Probe allocates `struct exynos_clkout`, determines the variant by matching the parent PMU device against `exynos_clkout_ids[]`, and chooses the node to use for clock lookup and provider publication. It then gathers up to 32 parent clocks by querying names `clkout0` through `clkout31`; missing entries are tolerated and replaced with `"none"`, while `parent_count` tracks the highest valid slot found.

Next, probe maps the PMU registers, configures the embedded `clk_gate` and `clk_mux` structures to operate on `EXYNOS_PMU_DEBUG_REG`, and registers a composite clock with `clk_hw_register_composite()`. If successful, it exposes the clock through `of_clk_add_hw_provider()`.

Removal deletes the provider, unregisters the composite clock, and unmaps the register block. Suspend saves the PMU debug register; resume writes it back.

## Dependencies

- Generic CCF mux/gate/composite support.
- OF clock lookup and provider APIs.
- Platform-driver and PM infrastructure.
- Parent PMU device compatibility strings for variant selection, not just the clkout child node.

## Integration Points

- Supported parent PMU compatibles include Exynos3250/4210/4212/4412 for Exynos4 layout and Exynos5250/5410/5420/5433 for Exynos5 layout.
- The driver is instantiated as a child of the PMU/MFD device and may inherit its OF node when it lacks one of its own.
- Parent clocks are provided by name (`clkout0` ... `clkout31`) from device tree or the surrounding clock topology; the mux mask determines how many selection bits in the PMU register are meaningful.
- The exported provider contains exactly one clock ID (`EXYNOS_CLKOUT_NR_CLKS == 1`).

## Risks

- Variant detection depends on the parent device relationship being correct. If instantiated outside the expected MFD/PMU structure, probe fails.
- The parent enumeration strategy uses the highest discovered valid index as `parent_count`, so sparse parent definitions at high indexes would still include lower `"none"` placeholders in the composite parent list.
- The mux and gate share one PMU debug register. Any external writer touching that register can race semantically with this driver even though local register updates are spinlock-protected.
- The implementation assumes only one output clock and a fixed PMU register layout; extending to newer SoCs would likely require more variant data than the current structure carries.

## Test/Build Signals

- There are no in-file tests. Build-time validation comes from successful compilation against CCF composite-clock APIs and the PMU child-driver model.
- Runtime signals include successful matching of the parent PMU device, successful registration of the `clkout` composite clock, and preservation of the PMU debug register across suspend/resume.
- The driver logs an explicit error if parent-device matching fails or if clock registration cannot complete.
