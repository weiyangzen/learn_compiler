# Research: sources/linux/arch/arm64/kvm/pmu-emul.c

## Purpose
This file implements the main PMUv3 virtualization model for arm64 KVM. It tracks per-vCPU PMU counters, backs countable events with kernel perf events, emulates software increments and counter chaining, exposes the PMU device attribute ABI, and drives overflow interrupt delivery to either the in-kernel VGIC or userspace.

## Important APIs/data structures
- `struct kvm_pmu` and `struct kvm_pmc`: per-vCPU PMU container and per-counter state, stored under `vcpu->arch.pmu`.
- Counter accessors: `kvm_pmu_get_counter_value()`, `kvm_pmu_set_counter_value()`, `kvm_pmu_set_counter_value_user()`, `kvm_pmu_set_counter_event_type()`.
- Lifecycle helpers: `kvm_pmu_vcpu_init()`, `kvm_pmu_vcpu_destroy()`, `kvm_vcpu_reload_pmu()`.
- Perf-event integration: `kvm_pmu_create_perf_event()`, `kvm_pmu_release_perf_event()`, `kvm_pmu_perf_overflow()`.
- Interrupt/update helpers: `kvm_pmu_update_state()`, `kvm_pmu_update_run()`, `kvm_pmu_should_notify_user()`, `kvm_pmu_nested_transition()`.
- UAPI entry points: `kvm_arm_pmu_v3_set_attr()`, `kvm_arm_pmu_v3_get_attr()`, `kvm_arm_pmu_v3_has_attr()`, `kvm_arm_pmu_v3_enable()`.

## Control flow
- VM-level PMU selection begins with `kvm_host_pmu_init()` registering host PMU instances and `kvm_arm_set_default_pmu()` or `KVM_ARM_VCPU_PMU_V3_SET_PMU` selecting one for a VM.
- Each vCPU initializes counter indices in `kvm_pmu_vcpu_init()`. The PMU device is finalized through `KVM_ARM_VCPU_PMU_V3_INIT`, which validates VGIC state, wires overflow IRQ ownership, and marks the PMU created.
- Guest writes to PMU counter or event-type sysregs eventually route into `kvm_pmu_set_pmc_value()` or `kvm_pmu_set_counter_event_type()`, which update emulated sysreg state and recreate the backing perf event if needed.
- `kvm_pmu_create_perf_event()` maps guest event IDs to host PMU event IDs, applies guest EL0/EL1/EL2 filters, computes the sample period from the emulated counter value, and creates a pinned kernel perf event unless the event is software increment, chained, filtered out, or unmappable.
- Hardware or software overflow sets `PMOVSSET_EL0` and may recursively increment chained counters. `kvm_pmu_update_state()` converts overflow state into a level-triggered PMU interrupt and injects it either through the VGIC or the `kvm_run` sync regs path.
- `kvm_vcpu_reload_pmu()` clamps guest enable/interrupt/overflow bitmaps to implemented counters and reprograms every counter.
- Nested transitions call `kvm_pmu_nested_transition()` to recreate only those events whose EL1 versus EL2 filtering semantics differ.

## Dependencies
- Linux perf core and Arm PMU driver interfaces from `<linux/perf_event.h>` and `<linux/perf/arm_pmu.h>`.
- KVM sysreg storage helpers such as `__vcpu_sys_reg()` and `__vcpu_assign_sys_reg()`.
- VGIC integration via `kvm_vgic_inject_irq()`, `kvm_vgic_set_owner()`, `vgic_initialized()`, and `vgic_is_v5()`.
- KVM architecture feature detection through ID register helpers and nested virtualization predicates.
- IRQ work and request/kick infrastructure for delivering overflow notifications safely outside NMI context.

## Integration points
- Serves as the backing implementation for PMU sysreg emulation and the Arm PMU device UAPI.
- Cooperates with [pmu.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/pmu.c) for host/guest EL0 count switching on VHE.
- Uses VM-level PMU filters and selected PMU instances to constrain visible events and maximum counter counts.
- Nested virtualization support is explicitly threaded through HPMN handling, hyp-reserved counters, and nested filter transitions.

## Risks
- Correctness depends on keeping emulated counter state synchronized with perf event counts; stale teardown or missed recreation would skew guest-visible values.
- Heterogeneous PMU handling is intentionally pragmatic and can preserve historical behavior where a chosen default PMU only matches a subset of CPUs.
- Event filtering and event-ID mapping are subtle; a bad filter or unmapped event quietly suppresses perf-event creation.
- Overflow status depends on the combined semantics of `PMCR_EL0`, `MDCR_EL2`, `PMINTENSET_EL1`, and `PMOVSSET_EL0`, which is easy to get wrong in future edits.
- Several policy choices are architecture-version-sensitive, especially 64-bit counter width, PMUv3p5 support, and nested EL2 counter reservation.

## Test/build signals
- Build signals include successful linkage to perf, Arm PMU, and VGIC support.
- High-value runtime tests are PMU device attribute configuration, event filtering, overflow interrupt injection, counter chaining, software increment, and nested PMU transitions.
- Regression signals include `pr_err_once("kvm: pmu event creation failed ...")`, failed counter enable debug messages, or mismatched `PMCEID` visibility versus configured filter state.
