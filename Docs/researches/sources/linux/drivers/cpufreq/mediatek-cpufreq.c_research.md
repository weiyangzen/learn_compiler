# Research: sources/linux/drivers/cpufreq/mediatek-cpufreq.c

## Purpose
This is the software-managed MediaTek CPU DVFS driver. It coordinates CPU clocks, intermediate clocks, OPP tables, and one or two regulators (`proc` and optional `sram`) to perform safe voltage/frequency transitions across CPU clusters.

## Important APIs/data structures
- `struct mtk_cpufreq_platform_data` encodes SoC voltage constraints such as allowed `Vsram - Vproc` deltas and optional CCI-frequency coupling.
- `struct mtk_cpu_dvfs_info` is the per-cluster state: shared CPUs, clocks, regulators, notifier, cached voltages, and frequency tracking.
- Core helpers are `mtk_cpufreq_voltage_tracking()`, `mtk_cpufreq_set_voltage()`, `mtk_cpufreq_set_target()`, `mtk_cpu_dvfs_info_init()`, and `mtk_cpufreq_opp_notifier()`.

## Control flow
- Module init registers a platform driver and a helper platform device used as cpufreq driver data.
- `mtk_cpufreq_probe()` only seeds the platform device pointer and SoC data; actual per-cluster setup is deferred to cpufreq policy init.
- `mtk_cpufreq_init()` looks up or creates `mtk_cpu_dvfs_info` for the policy CPU, builds or reuses OPP/shared-cluster state, and initializes the cpufreq policy from OPP data.
- `mtk_cpufreq_set_target()` locks regulator state, optionally raises voltage first, re-parents the CPU clock to an intermediate clock, retunes the original PLL, restores the parent, and then scales voltage down if allowed.
- `mtk_cpufreq_opp_notifier()` reacts to OPP voltage adjustments or disabled OPPs, including triggering a policy retarget if the current OPP becomes invalid.
- Exit releases OPP notifiers, clocks, regulators, and cluster bookkeeping.

## Dependencies
- Clock framework, regulator framework, OPP core, cpufreq core, OF CPU/CCI bindings, and platform-driver infrastructure.
- Some SoCs require a bound CCI frequency device before allowing lower CPU voltages.

## Integration points
- Uses OPP sharing masks and `operating-points-v2` bindings to group CPUs into DVFS domains.
- Registers an OPP notifier for live voltage/frequency table changes.
- Exposes multiple SoC-specific policy constraints through `of_device_id` platform data.

## Risks
- Transition rollback is complex: failures mid-sequence must restore parent clocks and voltages correctly.
- Voltage tracking with both `proc` and `sram` regulators is iterative and bounded by `vtrack_max`; misconfiguration can loop or under/overshoot.
- Dynamic OPP disable handling can trigger policy changes from a notifier context, which is subtle and easy to regress.

## Test/build signals
- Probe/init failures are well instrumented with `dev_err_probe()`, giving strong runtime diagnostics.
- Good validation points are correct OPP sharing, regulator enablement, intermediate-clock sequencing, and notifier-driven OPP updates.
- The SoC data table at the end of the file is a build/runtime signal that this driver is intended to cover many variants with different electrical limits.
