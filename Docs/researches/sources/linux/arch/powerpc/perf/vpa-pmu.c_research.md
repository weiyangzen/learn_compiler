# Research: sources/linux/arch/powerpc/perf/vpa-pmu.c

## Purpose
Provides a simple counting PMU for Virtual Processor Area counters on pSeries LPAR hosts. It exposes a small fixed event set backed by KVM-HV context-switch and runtime counters.

## Important APIs/Data Structures
- Event IDs: `L1_TO_L2_CS_LAT`, `L2_TO_L1_CS_LAT`, `L2_RUNTIME_AGG`.
- `get_counter_data()`: dispatches to task-scoped or CPU-scoped KVM-HV accessors.
- `struct pmu vpa_pmu`: perf registration object with `event_init/add/del/read`.
- Sysfs event and format groups expose the event code in `config:0-31`.

## Control Flow
- `vpa_pmu_event_init()` validates PMU type, rejects sampling and branch-stack use, and bounds event codes to 1..3.
- `vpa_pmu_add()` enables L2 counter accumulation on the current CPU, snapshots the initial counter value into `prev_count`, and starts counting.
- `vpa_pmu_read()` computes delta from `prev_count` and adds it to `event->count`.
- `vpa_pmu_del()` performs a final read and disables accumulation.
- Module init registers the PMU only on PowerVM LPAR hosts that are not KVM guests.

## Dependencies
- KVM-HV helper APIs from `asm/kvm_ppc.h` and `asm/kvm_book3s_64.h`.
- Perf core PMU registration and task attach-state handling.
- Firmware/platform detection through `firmware_has_feature(FW_FEATURE_LPAR)` and `is_kvm_guest()`.

## Integration Points
- Module name is `"pseries_vpa_pmu"`; PMU name is `"vpa_pmu"`.
- Userspace consumes it through standard perf counting interfaces.
- Task-attached events use VCPU-specific KVM-HV counters; CPU-attached events use aggregate counters.

## Risks
- `vpa_pmu_read()` accumulates deltas but does not refresh `prev_count`, so semantics depend on how perf core schedules read paths and may overcount if called repeatedly without reset.
- Counter enable/disable is done per CPU, so migration-sensitive behavior depends on perf/core constraints.
- Only three hard-coded events are supported.

## Test/Build Signals
- Build signal is successful module compilation against KVM-HV symbols.
- Runtime signals include PMU registration only on supported LPAR hosts and `perf stat -e vpa_pmu/.../` returning nonzero counts.
