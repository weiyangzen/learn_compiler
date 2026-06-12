# Research: sources/linux/drivers/cpufreq/mvebu-cpufreq.c

## Purpose
This file is a minimal enablement layer for Armada XP cpufreq. It does not implement its own cpufreq transitions; instead it registers OPPs and then instantiates the generic `cpufreq-dt` driver when the Device Tree looks modern enough.

## Important APIs/data structures
- There are no custom persistent structures beyond locals in the init function.
- `armada_xp_pmsu_cpufreq_init()` is the entire implementation.

## Control flow
- On `device_initcall`, the function first checks that the machine is compatible with `marvell,armadaxp`.
- It then verifies that the CPU clock node `marvell,armada-xp-cpu-clock` exposes the second register resource required by newer DT bindings; if not, it prints a firmware warning and exits without enabling cpufreq.
- For each present CPU it gets the CPU device and its clock, registers two OPPs (`rate` and `rate / 2`), marks the OPPs as shared for that CPU mask, and releases the clock.
- Finally it registers a simple `cpufreq-dt` platform device so the generic cpufreq driver can bind.

## Dependencies
- OF machine compatibility and address parsing, CPU devices, clock framework, OPP core, and the separate `cpufreq-dt` driver.

## Integration points
- Acts as a bridge between Armada XP DT/clock description and generic cpufreq infrastructure.
- Uses `dev_pm_opp_add()` and `dev_pm_opp_set_sharing_cpus()` rather than a custom cpufreq driver.

## Risks
- The implementation assumes exactly two supported operating points: nominal and half-rate.
- It returns early on several per-CPU failures, so partial OPP registration can matter operationally.
- Compatibility with old DTs is handled by silently not enabling cpufreq, which can look like missing functionality rather than an obvious failure.

## Test/build signals
- Main runtime signal is whether the `cpufreq-dt` platform device gets registered.
- The firmware warning about deprecated binding is an important validation path for old DTs.
- OPP registration success per CPU is the key behavior to exercise.
