# Research: sources/linux/drivers/cpufreq/tegra124-cpufreq.c

## Purpose
This Tegra124/Tegra114/Tegra210 driver prepares the clock tree for DFLL-based CPU scaling and then delegates policy management to `cpufreq-dt`. It exists mainly to switch the CPU clock source and to keep suspend/resume behavior coherent.

## Important APIs/Data Structures
- `struct tegra124_cpufreq_priv` stores the CPU clock and its PLLP/PLLX/DFLL parents plus the spawned `cpufreq-dt` platform device.
- `tegra124_cpu_switch_to_dfll()` aligns the DFLL rate with the current CPU rate, temporarily reparents through PLLP, enables DFLL, and switches the CPU clock to it.
- PM callbacks `tegra124_cpufreq_suspend()` and `tegra124_cpufreq_resume()` reparent between PLLP and DFLL across system sleep.

## Control Flow
- `tegra_cpufreq_init()` machine-matches the SoC family, registers a platform driver, and creates a platform device so probe can defer on clocks/regulators.
- Probe acquires CPU0’s DT node and clock handles, switches the CPU to DFLL, and registers `cpufreq-dt` through `cpufreq_dt_pdev_register()`.
- Suspend reparents the CPU to PLLP and disables DFLL; resume enables DFLL and reparents back, disabling CPUFreq entirely if resume cannot restore the clock path.
- Remove unregisters `cpufreq-dt` and releases clock references.

## Dependencies
- Linux common clock framework.
- DT CPU node clock names `cpu_g`, `dfll`, `pll_x`, and `pll_p`.
- The helper implementation in `cpufreq-dt.h`.

## Integration Points
- Acts as a board/SoC preparation layer for the generic DT CPUFreq driver.
- Hooks into system sleep via `dev_pm_ops`.
- Uses deferred probe behavior indirectly through the platform driver/device pair.

## Risks
- The driver assumes a specific Tegra clock topology and named clocks.
- Resume failure explicitly calls `disable_cpufreq()`, so clock restoration problems degrade the whole subsystem.
- There is no custom frequency table logic here; correctness depends on the DT OPP data consumed by `cpufreq-dt`.

## Test/Build Signals
- Entered through `module_init(tegra_cpufreq_init)`.
- Positive runtime signals are successful DFLL reparenting and successful `cpufreq-dt` device registration.
- Suspend/resume is a key validation path because the file’s main unique logic lives in PM callbacks.
