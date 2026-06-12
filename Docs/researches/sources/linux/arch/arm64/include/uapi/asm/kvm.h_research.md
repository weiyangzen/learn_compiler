# Research: sources/linux/arch/arm64/include/uapi/asm/kvm.h

## Purpose
- Defines the ARM64 KVM userspace ABI: vCPU register layouts, capability flags, register encodings, device-control groups, timer and interrupt wiring, and paravirtual firmware interfaces.

## Important APIs/data structures
- `struct kvm_regs`, `struct kvm_vcpu_init`, `struct kvm_guest_debug_arch`, `struct kvm_vcpu_events`, `struct kvm_arm_copy_mte_tags`, `struct kvm_arm_counter_offset`, `struct kvm_smccc_filter`, and related enums form the main data ABI.
- Macro families encode register spaces such as `KVM_REG_ARM_CORE`, `KVM_REG_ARM64_SYSREG`, `KVM_REG_ARM64_SVE_*`, firmware pseudo-registers, VGIC device groups, vCPU PMU or timer controls, and PSCI helpers.
- The header also exposes VGIC address sizes, target CPU IDs, PMU filter actions, and feature-ID mask range structures.

## Control flow
- Userspace uses the constants and structures to prepare ioctls, one-reg accesses, and device-control commands; the kernel side decodes those numeric encodings elsewhere.
- The register encoding macros build composite IDs from coprocessor and sysreg fields so that generic KVM one-reg APIs can target ARM64 state precisely.
- Several comments document ABI traps, including the intentionally preserved swapped encodings for `KVM_REG_ARM_TIMER_CVAL` and `KVM_REG_ARM_TIMER_CNT`.

## Dependencies
- Depends on generic KVM UAPI conventions, Linux PSCI types, the ARM64 ptrace register layout, and SVE context sizing macros.

## Integration points
- This is one of the core external ABIs between ARM64 KVM and VMMs such as QEMU, crosvm, or custom hypervisor managers.
- It also aligns with userspace tooling that snapshots guest state, filters SMCCC, configures VGIC instances, or negotiates paravirtual features.

## Risks
- The file is ABI-frozen in many places; mistakes often cannot be corrected, only documented and carried forward, as shown by the timer register warning.
- Because many register IDs are synthesized from bitfields, off-by-one or width mistakes lead to silent misaddressing rather than type failures.
- The SVE, MTE, PAC, GCS, and feature-register sections carry evolving architectural state, so backward compatibility pressure is high.

## Test/build signals
- Strong signals come from userspace VMM builds, KVM selftests, and successful compilation of both kernel and headers-install paths.
- The header is sensitive to feature config because many structures and register ranges are consumed conditionally by userspace tooling.
