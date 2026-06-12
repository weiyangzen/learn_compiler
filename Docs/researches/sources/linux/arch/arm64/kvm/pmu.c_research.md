# Research: sources/linux/arch/arm64/kvm/pmu.c

## Purpose
This file handles the small but critical part of PMU virtualization that must track host-versus-guest EL0 counting state on a physical CPU, especially on VHE systems where host and guest share underlying PMU registers differently.

## Important APIs/data structures
- `struct kvm_pmu_events`: per-CPU bitmap pair tracking events that should count in host or guest EL0.
- `kvm_set_pmu_events()`, `kvm_clr_pmu_events()`: update that per-CPU tracking based on perf event attributes.
- `kvm_vcpu_pmu_restore_guest()` and `kvm_vcpu_pmu_restore_host()`: toggle `PMEVTYPERn`/`PMCCFILTR`/`PMICFILTR` EL0 exclusion bits on entry/exit.
- `kvm_set_pmuserenr()`: captures host `PMUSERENR_EL0` when KVM temporarily loads the guest value on VHE.
- `kvm_vcpu_pmu_resync_el0()`: requests reapplication of guest EL0 PMU state after host-side interruption.

## Control flow
- `kvm_set_pmu_events()` is called when perf creates or updates events. It ignores non-PMUv3 systems and cases where host/guest switching is unnecessary.
- For events requiring switching, it marks the event bit in `events_host` and/or `events_guest` according to perf exclusion flags.
- On guest entry, `kvm_vcpu_pmu_restore_guest()` disables preemption, snapshots the per-CPU bitmaps, enables EL0 counting for guest-tagged events, and disables it for host-tagged events.
- On guest exit, `kvm_vcpu_pmu_restore_host()` performs the inverse.
- `kvm_set_pmuserenr()` records the host userspace-visible `PMUSERENR_EL0` value into the host CPU context if KVM is currently managing a guest PMUSERENR on VHE.
- If host code interrupts guest execution while manipulating PMU state, `kvm_vcpu_pmu_resync_el0()` asks the vCPU run loop to restore guest EL0 filter state later.

## Dependencies
- Perf PMU attribute semantics from `<linux/perf_event.h>` and Arm PMU constants from `<linux/perf/arm_pmu.h>`.
- VHE capability helpers `has_vhe()` and `system_supports_pmuv3()`.
- Direct PMU sysreg accessors such as `read_pmevtypern()`, `write_pmevtypern()`, `read_pmccfiltr()`, and `write_pmicfiltr()`.
- Running-vCPU helpers like `kvm_get_running_vcpu()` and request injection via `kvm_make_request()`.

## Integration points
- Complements `pmu-emul.c`: that file handles guest-visible PMU emulation and perf-event backing, while this file handles host/guest EL0 counting transitions on the pCPU.
- Called from vCPU load/put paths and PMU sysreg handling.
- Interacts with host CPU context save/restore through `host_ctxt`.

## Risks
- The logic is VHE-specific in several paths; callers must not assume it applies equally to nVHE.
- Incorrect `exclude_user`, `exclude_host`, or `exclude_guest` interpretation would cause host or guest events to count in the wrong context.
- `kvm_vcpu_pmu_restore_guest()` is preempt-sensitive because it can be called from sysreg handling, not only from non-preemptible vCPU entry code.

## Test/build signals
- Build confidence comes from the presence of PMUv3 and Arm perf register helpers.
- Behavioral validation should include VHE hosts with host-only, guest-only, and shared perf events to confirm EL0 count routing.
- A useful negative signal is guest/host counter skew when crossing guest entry/exit or after interrupts that trigger `KVM_REQ_RESYNC_PMU_EL0`.
