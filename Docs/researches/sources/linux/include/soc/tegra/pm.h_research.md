# Research: sources/linux/include/soc/tegra/pm.h

## Purpose

This header defines Tegra system suspend modes and low-level ARM Tegra suspend/resume helper APIs.

## Important APIs/data structures

- `enum tegra_suspend_mode`: `TEGRA_SUSPEND_NONE`, `LP2` for CPU voltage off, `LP1` for CPU voltage off plus DRAM self-refresh, `LP0` for CPU and core voltage off plus DRAM self-refresh, plus max and not-ready sentinels.
- `tegra_pm_validate_suspend_mode()`: validates or downgrades a requested suspend mode.
- `tegra_resume()`: low-level resume entry point.
- CPU suspend helpers: `tegra30_pm_secondary_cpu_suspend()`, `tegra_pm_clear_cpu_in_lp2()`, `tegra_pm_set_cpu_in_lp2()`, `tegra_pm_enter_lp2()`, and `tegra_pm_park_secondary_cpu()`.
- `tegra_pm_init_suspend()`: initializes Tegra suspend support.

## Control flow

Platform suspend code validates the requested Tegra low-power mode, initializes suspend support, parks or suspends secondary CPUs when required, marks CPU LP2 state, enters LP2 or a deeper PMC-mediated mode, and resumes through the low-level resume entry. The exact implementations exist only for ARM Tegra sleep builds.

## Dependencies

The header includes Linux errno values. Real declarations are enabled only when `CONFIG_PM_SLEEP`, `CONFIG_ARM`, and `CONFIG_ARCH_TEGRA` are all set; otherwise stubs return `TEGRA_SUSPEND_NONE`, `-ENOTSUPP`, or no-op.

## Integration points

`pmc.h` includes this header and exposes PMC suspend-mode get/set/enter helpers around the same enum. Tegra CPU idle, SMP, flow-controller, and PMC code use these declarations to coordinate low-level CPU and system sleep.

## Risks

Suspend mode semantics are hardware-specific and deeper modes have stronger requirements around CPU parking, DRAM self-refresh, and core voltage. Disabled stubs silently downgrade suspend to none or report unsupported, so platform code must propagate those results. Low-level resume entry points are sensitive to calling convention and platform state.

## Test/build signals

Build signals include ARM Tegra sleep-enabled and sleep-disabled configs. Runtime signals include validated suspend-mode selection, successful LP2 entry/exit, correct secondary CPU park/resume behavior, and no unexpected `-ENOTSUPP` from suspend helpers on supported hardware.
