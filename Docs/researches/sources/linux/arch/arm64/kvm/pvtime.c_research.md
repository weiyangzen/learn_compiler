# Research: sources/linux/arch/arm64/kvm/pvtime.c

## Purpose
This file implements arm64 KVM paravirtual stolen-time support. It lets a guest register a shared GPA for `pvclock_vcpu_stolen_time`, reports feature availability through an SMCCC hypercall, and updates the stolen-time field from host scheduler delay accounting.

## Important APIs/data structures
- `kvm_update_stolen_time(struct kvm_vcpu *vcpu)`: increments the guest-visible stolen-time counter.
- `kvm_hypercall_pv_features(struct kvm_vcpu *vcpu)`: reports whether PV time features are available for this vCPU.
- `kvm_init_stolen_time(struct kvm_vcpu *vcpu)`: zeroes the guest structure and snapshots the initial scheduler delay.
- Attribute handlers: `kvm_arm_pvtime_set_attr()`, `kvm_arm_pvtime_get_attr()`, `kvm_arm_pvtime_has_attr()`.
- `vcpu->arch.steal.{base,last_steal}`: tracks the guest GPA and the last observed host `run_delay`.

## Control flow
- Userspace enables the feature by writing `KVM_ARM_VCPU_PVTIME_IPA` through `kvm_arm_pvtime_set_attr()`.
- The setter validates global support, the attribute ID, user pointer readability, 64-byte alignment, one-time initialization, and that the GPA lands in a valid memslot.
- `kvm_init_stolen_time()` is called when the guest requests activation; it snapshots the current task's `sched_info.run_delay`, zeroes the shared structure, and returns the configured GPA.
- `kvm_hypercall_pv_features()` answers supported feature IDs only when the vCPU has a configured stolen-time GPA.
- `kvm_update_stolen_time()` acquires the VM SRCU read lock, reads the current guest field, computes the delta in host scheduler `run_delay`, writes back the updated little-endian counter, and updates `last_steal`.

## Dependencies
- Host scheduler accounting via `current->sched_info.run_delay` and `sched_info_on()`.
- KVM guest-memory helpers `kvm_get_guest()`, `kvm_put_guest()`, `kvm_write_guest_lock()`, `gfn_to_hva()`, and SRCU-protected memslot lookup.
- Arm SMCCC hypercall constants for PV time features.
- The pvclock ABI structure from `<asm/pvclock-abi.h>`.

## Integration points
- Exposed to userspace through the KVM vCPU device-attribute ABI.
- Consumed by guest code through an SMCCC hypercall plus a shared-memory page.
- Updated from the vCPU run loop or related scheduling hooks whenever KVM wants to refresh stolen-time accounting.

## Risks
- The feature is unavailable if scheduler statistics are disabled, so guest capability probing must handle that gracefully.
- Memory validation is limited to “valid memslot”; the guest is responsible for provisioning a correctly sized/shared page.
- Stolen time is derived from host scheduler delay, which is useful but not a full accounting of every possible virtualization stall.

## Test/build signals
- Build signals include successful integration with sched stats and pvclock ABI headers.
- Runtime tests should cover attribute set/get/has behavior, SMCCC feature probing, and monotonic stolen-time growth while a vCPU is descheduled.
- Negative tests should verify rejection of unaligned GPAs, duplicate initialization, and invalid memslot addresses.
