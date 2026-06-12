# Research: sources/linux/drivers/cpuidle/cpuidle-big_little.c

## Purpose
This driver provides cpuidle support for older ARM big.LITTLE systems using MCPM. It installs separate cpuidle drivers for LITTLE and big cores and routes deep idle entry through CPU suspend plus MCPM power-management hooks.

## Important APIs/Data Structures
- `bl_idle_little_driver` and `bl_idle_big_driver` are separate `cpuidle_driver` instances with distinct latency/residency defaults.
- `bl_powerdown_finisher()` is the no-trace low-level finisher that installs the CPU resume vector and enters MCPM suspend.
- `bl_enter_powerdown()` wraps the deep state with `cpu_pm_enter()`, tracing hooks, `cpu_suspend()`, and `mcpm_cpu_powered_up()`.
- `bl_idle_driver_init()` allocates and populates the cpumask for one CPU part number.

## Control Flow
- `bl_idle_init()` first checks machine compatibility and MCPM availability.
- It initializes one driver for Cortex-A7 CPUs and one for Cortex-A15 CPUs, optionally extends each from DT idle-state nodes, and registers both drivers.
- Deep idle entry goes through `cpu_suspend()` into `bl_powerdown_finisher()`, which hands control to MCPM and later returns through `cpu_resume`.

## Dependencies
- ARM MCPM support, `cpu_suspend()`, and architecture CPU-part detection.
- DT idle-state parsing support.
- ARM cpuidle tracing/PM helpers.

## Integration Points
- Enabled by `CONFIG_ARM_BIG_LITTLE_CPUIDLE`.
- Tightly integrated with MCPM rather than PSCI.
- Uses separate cpuidle drivers with distinct cpumasks to model heterogeneous clusters.

## Risks
- The driver comments explicitly call out mismatches between cluster-level power behavior and governor assumptions.
- It hard-codes Cortex-A7/Cortex-A15 differentiation and a small set of compatible machines.
- Allocation and registration rollback must handle two parallel driver instances correctly.

## Test/Build Signals
- Entered by `device_initcall(bl_idle_init)`.
- Positive signals are successful machine/MCPM gating, DT idle-state parsing, and registration of both big and little drivers.
- Validation should include cluster powerdown/wakeup on both CPU types and correct behavior when only one class of core is present.
