# Research: sources/linux/arch/arm64/kvm/psci.c

## Purpose
This file emulates the PSCI interface for arm64 KVM guests. It handles vCPU power-state calls, affinity queries, and system-wide shutdown/reset/suspend requests, translating trapped HVC-based PSCI calls into KVM state transitions or userspace exits.

## Important APIs/data structures
- `kvm_psci_call(struct kvm_vcpu *vcpu)`: top-level dispatcher based on the guest-advertised PSCI version.
- Version-specific handlers: `kvm_psci_0_1_call()`, `kvm_psci_0_2_call()`, `kvm_psci_1_x_call()`.
- CPU state helpers: `kvm_psci_vcpu_suspend()`, `kvm_psci_vcpu_on()`, `kvm_psci_vcpu_affinity_info()`.
- System-event helpers: `kvm_prepare_system_event()`, `kvm_psci_system_off()`, `kvm_psci_system_reset()`, `kvm_psci_system_suspend()`, and versioned `*_off2`/`*_reset2`.
- `struct vcpu_reset_state`: used to stage the target PC, endianness, and register zero value for PSCI `CPU_ON`.

## Control flow
- `kvm_psci_call()` reads the SMCCC function ID, rejects illegal 64-bit PSCI calls from 32-bit guests, then dispatches to the handler for PSCI 0.1, 0.2, or 1.x.
- `CPU_SUSPEND` is modeled as `WFI`; KVM blocks the vCPU until an interrupt-like wake event occurs.
- `CPU_OFF` powers down the current vCPU immediately through `kvm_arm_vcpu_power_off()`.
- `CPU_ON` validates the target MPIDR, ensures the target vCPU exists and is stopped, writes a `reset_state`, issues `KVM_REQ_VCPU_RESET`, marks the target runnable, and wakes it.
- `AFFINITY_INFO` scans all vCPUs in the VM to report whether any matching affinity level is currently on.
- `SYSTEM_OFF`, `SYSTEM_RESET`, `SYSTEM_OFF2`, and `SYSTEM_RESET2` populate `run->system_event`, stop all vCPUs, and exit to userspace with `KVM_EXIT_SYSTEM_EVENT`.
- `SYSTEM_SUSPEND` exits to userspace without rewriting guest registers because userspace needs the original SMCCC arguments.

## Dependencies
- SMCCC helper accessors such as `smccc_get_function()`, `smccc_get_arg*()`, and `smccc_set_retval()`.
- KVM MP-state and vCPU wakeup helpers like `kvm_arm_vcpu_stopped()`, `kvm_vcpu_wake_up()`, and `kvm_make_request(KVM_REQ_VCPU_RESET, ...)`.
- Userspace exit ABI through `struct kvm_run` system-event fields.
- KVM PSCI version tracking via `kvm_psci_version(vcpu)`.

## Integration points
- Invoked from the KVM HVC hypercall trap path when the trapped function number lies in the PSCI/SMCCC range.
- Interacts directly with [reset.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/reset.c) via `KVM_REQ_VCPU_RESET` and staged `reset_state`.
- Hands system-wide actions to userspace rather than trying to emulate host shutdown/reset inside the kernel.

## Risks
- The implementation intentionally simplifies `CPU_SUSPEND` to `WFI`, which preserves architectural usefulness but not every PSCI nuance.
- Ordering in `CPU_ON` is subtle: reset state must become visible before `RUNNABLE` state via the explicit write barrier.
- Userspace that ignores `KVM_EXIT_SYSTEM_EVENT` can resume the guest after shutdown/reset requests; the file mitigates this by preloading `INTERNAL_FAILURE`.
- PSCI feature exposure is version-gated and tied to KVM flags such as system suspend enablement, so mismatched configuration can confuse guests.

## Test/build signals
- Build-time confidence is mostly from Arm SMCCC/KVM header integration.
- Good runtime tests cover PSCI versions 0.1, 0.2, 1.0, 1.1, and 1.3, plus 32-bit guests invoking 64-bit function IDs.
- Important behavior checks are `CPU_ON` reset-state propagation, affinity reporting, and correct `KVM_EXIT_SYSTEM_EVENT` payloads for shutdown/reset/suspend paths.
