# Research: sources/linux/arch/arm/mach-tegra/pm.c

## Purpose
- Owns the Tegra suspend stack, including LP1/LP2 entry decisions, IRAM save areas, and CPU park/resume helpers.
- The main implementation entry points in this file are `tegra_tear_down_cpu_init, restore_cpu_complex, suspend_cpu_complex, tegra_pm_clear_cpu_in_lp2, tegra_pm_set_cpu_in_lp2, tegra_sleep_cpu, and 10 more`, which anchor the machine-specific boot or power-management sequence.

## Important APIs/Data Structures
- Key C-visible routines are `tegra_tear_down_cpu_init, restore_cpu_complex, suspend_cpu_complex, tegra_pm_clear_cpu_in_lp2, tegra_pm_set_cpu_in_lp2, tegra_sleep_cpu, tegra_pm_set, tegra_pm_enter_lp2, and 8 more`.
- Important structures or typed globals include `tegra_lp1_iram, platform_suspend_ops`.
- The suspend-ops table exposes `.valid		= suspend_valid_only_mem, .enter		= tegra_suspend_enter`.

## Control Flow
- The low-power flow is callback-driven through `.valid		= suspend_valid_only_mem, .enter		= tegra_suspend_enter`.

## Dependencies
- Direct header dependencies include `linux/clk/tegra.h, linux/cpumask.h, linux/cpu_pm.h, linux/delay.h, linux/err.h, linux/io.h, linux/kernel.h, linux/slab.h, and 18 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `iomap.h, pm.h, reset.h, sleep.h`.

## Integration Points
- It also shares state or declarations with sibling files through `iomap.h, pm.h, reset.h, sleep.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `BUG_ON(cpu != 0);, BUG_ON(!(*cpu_in_lp2 & BIT(phy_cpu_id)));, and 3 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
