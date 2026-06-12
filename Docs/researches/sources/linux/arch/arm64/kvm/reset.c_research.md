# Research: sources/linux/arch/arm64/kvm/reset.c

## Purpose
This file owns arm64 KVM vCPU reset and finalization logic. It establishes architectural reset state for general-purpose and system registers, handles SVE enable/finalization storage, tears down per-vCPU allocations, and computes the host-wide IPA size limit used by KVM stage-2 setup.

## Important APIs/data structures
- `kvm_reset_vcpu(struct kvm_vcpu *vcpu)`: central reset routine used during vCPU init and PSCI-driven CPU bring-up.
- SVE lifecycle helpers: `kvm_arm_init_sve()`, `kvm_vcpu_enable_sve()`, `kvm_vcpu_finalize_sve()`, `kvm_arm_vcpu_finalize()`, `kvm_arm_vcpu_is_finalized()`.
- Destruction helper: `kvm_arm_vcpu_destroy()`.
- IPA limit helpers: `kvm_get_pa_bits()`, `get_kvm_ipa_limit()`, `kvm_set_ipa_limit()`.
- `struct vcpu_reset_state`: consumed during PSCI `CPU_ON` to seed PC, endianness, and x0/r0.

## Control flow
- Boot-time SVE setup in `kvm_arm_init_sve()` queries the maximum virtualizable vector length, caps it to ABI limits, mirrors the host maximum into nVHE state, and warns if guests must use a smaller length than the host.
- When a vCPU advertises SVE but is not finalized, `kvm_reset_vcpu()` calls `kvm_vcpu_enable_sve()` so userspace can still refine vector-length state before finalization.
- `kvm_arm_vcpu_finalize()` handles `KVM_ARM_VCPU_SVE` by validating configuration, allocating zeroed SVE save state, sharing it with hyp, and setting `VCPU_SVE_FINALIZED`.
- `kvm_reset_vcpu()` snapshots and clears any pending `reset_state`, disables preemption, puts the vCPU if currently loaded, applies SVE reset behavior, chooses reset `PSTATE` based on AArch32 versus EL1 versus nested-EL2 mode, clears GPR/FP/sysreg state, and then applies any PSCI-provided reset PC/endianness/x0 overrides.
- It finishes by resetting the virtual timer and reloading the vCPU if it had been resident on a CPU.
- `kvm_set_ipa_limit()` runs at init time, reads sanitized `ID_AA64MMFR0_EL1`, enforces KVM's supported PARange/TGRAN constraints, and stores the resulting global IPA bit limit.

## Dependencies
- KVM sysreg reset helpers and vCPU load/put paths.
- SVE core helpers such as `sve_max_virtualisable_vl()`, `vcpu_sve_state_size()`, and `sve_vl_valid()`.
- Hyp memory sharing helpers `kvm_share_hyp()` and `kvm_unshare_hyp()`.
- Virtual timer reset via `kvm_timer_vcpu_reset()`.
- CPU feature register decoding for PARange/TGRAN checks.

## Integration points
- PSCI `CPU_ON` in [psci.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/psci.c) stages reset requests that are consumed here.
- Nested virtualization support shows up in the EL2 reset `PSTATE` choice and destruction of nested-VNCR allocations.
- `kvm_get_pa_bits()` feeds stage-2 setup in other MMU files, including nested stage-2 creation.

## Risks
- Reset can run both for unloaded vCPUs and for loaded vCPUs responding to another vCPU's PSCI request, so the preemption and put/load sequencing is easy to break.
- SVE finalization is one-way; missing or inconsistent userspace configuration before finalization yields hard failures or frozen state.
- `kvm_set_ipa_limit()` is global and conservative; changing supported page-size or LPA2 assumptions elsewhere requires this logic to stay in sync.
- `kvm_arm_vcpu_destroy()` frees several nested-virtualization allocations, so ownership mistakes outside this file would turn into use-after-free risks.

## Test/build signals
- Build signals include SVE support, timer support, and CPU feature register helpers.
- Strong runtime tests are vCPU reset after PSCI `CPU_ON`, AArch32 reset entry, nested-EL2 reset state, SVE finalization and reset behavior, and IPA-limit computation on systems with varying PARange/LPA2/TGRAN capabilities.
- Log messages about guest SVE vector-length limitation or unsupported stage-2 granules are useful early indicators of configuration mismatch.
