# Research: sources/linux/include/kvm/arm_pmu.h

## Purpose
This header defines ARM KVM PMUv3 virtualization state and entry points, with stubs when hardware perf events or KVM PMU support are unavailable.

## Important APIs/Data Structures
Enabled builds define `struct kvm_pmc`, `struct kvm_pmu_events`, `struct kvm_pmu`, and `struct arm_pmu_entry`. APIs cover counter values, implemented/access masks, PMCEID, vCPU init/destroy, reprogramming, flush/sync, overflow notification, PMCR handling, event type setup, PMU attributes, enablement, host/guest restore, EL0 resync, default PMU selection, max counters, nested transitions, and hypervisor-counter checks.

## Control Flow
The vCPU PMU state owns counter/perf-event bindings and IRQ state. Before vCPU run, `kvm_pmu_update_vcpu_events()` snapshots host/guest PMU event state when needed. Register handlers update counters, event types, PMCR state, and software increments. Load/put paths restore guest and host PMU state around execution.

## Dependencies
It depends on perf events, ARM PMUv3 definitions, KVM feature bits, VHE/system PMUv3 checks, irq work, and VGIC IRQ wiring.

## Integration Points
It integrates with KVM vCPU feature setup, device attributes, VGIC PPI delivery, perf-event backends, run-loop state synchronization, and nested virtualization handling.

## Risks
PMU virtualization is highly config dependent. Disabled builds return harmless defaults or `-ENXIO`, so callers must tolerate unavailable PMU support. Counter masks, EL0 event state, and host/guest restore ordering are risk areas.

## Test/Build Signals
Builds should cover both enabled and stub configurations. Runtime tests should cover PMU feature probing, counter reads/writes, overflow IRQs, userspace attributes, and guest migration state.
