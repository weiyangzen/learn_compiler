# Research: sources/linux/drivers/perf/arm_v7_pmu.c

## Purpose
This file implements ARMv7 CPU PMU support for Cortex-A5/A7/A8/A9/A12/A15/A17 and Qualcomm Krait/Scorpion PMUs. It maps generic and cache perf events to implementation-specific event numbers, programs ARMv7 PMNC registers, handles overflow interrupts, supports PMUv2 exclusion filters on capable cores, discovers counter counts, and implements Qualcomm extended PMRESR/LPM event selection.

## Important APIs/Data Structures
The file defines architectural ARMv7 event constants, per-core event maps and cache maps, PMU sysfs event and format groups, PMNC register helpers, and init functions for each supported compatible. `armv7pmu_init` installs common callbacks: `armv7pmu_handle_irq`, `armv7pmu_enable_event`, `armv7pmu_disable_event`, `armv7pmu_read_counter`, `armv7pmu_write_counter`, `armv7pmu_get_event_idx`, `armv7pmu_clear_event_idx`, `armv7pmu_start`, `armv7pmu_stop`, and `armv7pmu_reset`.

Qualcomm paths add `krait_pmu_*` and `scorpion_pmu_*` callbacks. Their event encoding uses region, event code, group, and CPU/Venum prefix fields in `hwc->config_base`; additional bits in `pmu_hw_events->used_mask` reserve PMRESR/LPM columns so incompatible events cannot be scheduled together.

## Control Flow
Device-tree probe calls `arm_pmu_device_probe` with a compatible table mapping each core to its init function. Generic ARMv7 initialization sets common callbacks, then the per-core init function names the PMU, selects the correct event map, installs PMUv1 or PMUv2 sysfs groups, optionally enables `armv7pmu_set_event_filter`, and calls `armv7_probe_num_events` to read PMNC.N on one supported CPU and set the counter mask plus the cycle counter.

Event mapping uses `armpmu_map_event` with 8-bit raw encodings for standard ARMv7 PMUs and 20-bit raw encodings for Krait/Scorpion extended events. Counter allocation places CPU cycles on the dedicated cycle counter and other events on the first available event counter. Enable writes PMNx event selection when required, enables interrupt generation, and enables the counter. Disable clears the counter enable bit, disables interrupts, and clears any pending overflow flag.

Overflow handling reads and clears PMNC flags, checks each active counter, updates the perf count, reloads the period, and signals perf overflow. Start and stop toggle the global PMNC enable bit. Reset optionally enables secure user non-invasive debug access when `secure_access` is set, disables all counters and interrupts, and resets cycle/event counters.

Krait and Scorpion extended event flows program PMRESR/LPM/Venum registers before enabling PMNC counters, clear those register groups on disable, reset all extension registers on reset, and enforce one event per region/group column during allocation.

## Dependencies
The file depends on ARMv7 CP15 PMU registers, VFP/CPACR access for Venum events, common ARM PMU helpers, device-tree probing, perf sysfs attribute helpers, IRQ register access, and CPU SMP calls for counter discovery. Qualcomm extension paths depend on implementation-specific coprocessor registers and optional `qcom,no-pc-write` device-tree property.

## Integration Points
`arm_pmu_platform.c` supplies resource parsing and registration. The common ARM PMU core supplies perf glue, IRQ dispatch, hotplug, and power management. Perf users see per-core sysfs event lists and `format/event`. Device-tree compatible strings select standard ARM or Qualcomm-specific behavior.

## Risks
Event maps vary by CPU, and some cache mappings combine read/write semantics when hardware lacks separation. PMUv2 exclusion filtering exists only on selected cores; PMUs without `set_event_filter` are registered with no-exclude capability by the common core. Krait/Scorpion column constraints consume extra `used_mask` bits beyond physical counters, so allocation and clear paths must remain paired. Venum event setup temporarily changes coprocessor and FPEXC state and asserts non-preemptible context. The code notes that `irq_work_run` in the interrupt path assumes interrupts are disabled and is not suitable for NMI delivery.

## Test/Build Signals
Build coverage requires 32-bit ARMv7 PMU platform support, plus VFP support for Qualcomm Venum paths. Runtime tests should cover each compatible string, PMNC counter-count discovery, PMUv1 versus PMUv2 sysfs groups, event mapping for core-specific cache events, exclusion filters on A7/A12/A15/A17/Krait, cycle-counter allocation, overflow handling, secure-reg-access reset behavior, Krait `qcom,no-pc-write`, Krait/Scorpion PMRESR group conflict rejection, and CPU hotplug reset through the common ARM PMU core.
