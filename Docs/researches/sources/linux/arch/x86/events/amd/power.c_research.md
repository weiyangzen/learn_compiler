# Research: sources/linux/arch/x86/events/amd/power.c

## Purpose
This file implements the AMD Processor Power Reporting perf PMU. It exposes a system-wide `power` PMU that converts two MSRs, a compute-unit power accumulator and the PTSC timebase, into an accumulated power measurement reported as perf counts.

## Important APIs/Data Structures
- `event_update()`: core sampling routine that reads `MSR_F15H_CU_PWR_ACCUMULATOR` and `MSR_F15H_PTSC`, handles accumulator wraparound, derives power over elapsed time, and adds the result to `event->count`.
- `pmu_event_init()`: validates that the event is for this PMU, is not sampling-based, and requests the only supported event selector (`event=0x01`).
- `pmu_event_add()`, `pmu_event_start()`, `pmu_event_stop()`, `pmu_event_del()`, `pmu_event_read()`: minimal perf PMU lifecycle implementation built around software reads rather than interrupt-driven counters.
- `cpu_mask`: tracks one representative CPU per compute unit, since power is measured per CU/package and contexts may need migration when CPUs go offline.
- `pmu_class`: the registered `struct pmu`, including sysfs attribute groups for `cpumask`, `events/power-pkg`, and the event format.

## Control Flow
Module initialization begins in `amd_power_pmu_init()`. It accepts only matching AMD family 0x15 systems with `X86_FEATURE_ACC_POWER`, reads the power sample ratio from CPUID leaf `0x80000007`, reads the maximum accumulator value from `MSR_F15H_CU_MAX_PWR_ACCUMULATOR`, installs CPU hotplug callbacks, and registers the PMU under the name `power`.

Event creation goes through `pmu_event_init()`, which rejects non-power events, sampling periods, and unsupported config values. Once accepted, `pmu_event_add()` marks the event stopped and up-to-date, and optionally calls `__pmu_event_start()`. Start captures the current PTSC and power accumulator snapshot into `event->hw`.

Reads and stop-with-update both call `event_update()`. That function computes:
- `delta`: change in CU power accumulator, with explicit wrap handling using `max_cu_acc_power`;
- `tdelta`: change in PTSC;
- final count increment: `delta * cpu_pwr_sample_ratio * 1000 / tdelta`.

CPU hotplug support is handled by `power_cpu_init()` and `power_cpu_exit()`. The init path selects one online CPU per compute unit into `cpu_mask`. The exit path clears the departing CPU and, if a sibling remains, migrates the PMU context to that sibling with `perf_pmu_migrate_context()`.

Module exit removes the hotplug state and unregisters the PMU.

## Dependencies
- Linux perf core, module infrastructure, CPU topology helpers, and sysfs PMU attribute helpers.
- AMD-specific MSRs `MSR_F15H_CU_PWR_ACCUMULATOR`, `MSR_F15H_PTSC`, and `MSR_F15H_CU_MAX_PWR_ACCUMULATOR`.
- CPUID helpers for feature detection and ratio extraction.
- Sibling topology via `topology_sibling_cpumask()` and perf context migration via `perf_pmu_migrate_context()`.

## Integration Points
- Registers a standalone perf PMU named `power` with `perf_pmu_register()`.
- Exposes sysfs metadata for `cpumask`, event encoding, unit (`mWatts`), and scale (`1e-3` from micro-Watts).
- Uses CPU hotplug state callbacks to keep the PMU bound to valid representative CPUs.

## Risks
- The count derivation divides by `tdelta` and assumes PTSC advances monotonically; any abnormal PTSC behavior would directly distort reported power.
- Only one event selector is supported, so future hardware extensions would require explicit changes here.
- Context migration depends on sibling topology correctly representing compute-unit membership.
- The PMU advertises `PERF_PMU_CAP_NO_EXCLUDE`; callers expecting user/kernel filtering support will not get it.
- This is software-updated accounting on top of hardware snapshots, so stale counts are possible if readers do not trigger updates.

## Test/Build Signals
- Build-time signals are successful resolution of perf PMU registration helpers, CPU hotplug APIs, and AMD MSR/CPUID definitions.
- Runtime success should show a registered `power` PMU, a populated `cpumask`, and acceptance of `event=0x01` while rejecting sampling modes or unsupported encodings.
- Initialization fails cleanly on unsupported CPUs, missing accumulator-power support, or if the max-accumulator MSR cannot be read.
