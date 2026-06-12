# Research: sources/linux/arch/arm64/include/asm/virt.h

## Purpose
- Defines the ARM64 hypervisor stub hypercall ABI and helper predicates for boot mode, VHE state, and protected KVM state.

## Important APIs/data structures
- Constants `HVC_SET_VECTORS`, `HVC_SOFT_RESTART`, `HVC_RESET_VECTORS`, `HVC_FINALISE_EL2`, `HVC_GET_ICH_VTR_EL2`, and `HVC_STUB_ERR` describe the stub hypercall contract.
- `__boot_cpu_mode`, `__hyp_set_vectors()`, `__hyp_reset_vectors()`, `is_kvm_arm_initialised()`, and `pkvm_force_reclaim_guest_page()` are the externally visible symbols.
- Inline helpers such as `is_hyp_mode_available()`, `is_hyp_mode_mismatched()`, `is_kernel_in_hyp_mode()`, `has_vhe()`, `has_hvhe()`, `is_protected_kvm_enabled()`, and `is_hyp_nvhe()` expose the execution model.

## Control flow
- Most helpers first special-case pKVM because protected mode changes the meaning of boot mode checks after CPUs start entering EL1.
- The VHE and protected-mode helpers branch on whether code is built for VHE or nVHE hyp contexts before falling back to system capability checks.

## Dependencies
- Depends on ptrace register definitions, section symbols, sysreg accessors, cpufeature static keys and cpucap queries.

## Integration points
- Used by early boot, reset, KVM hyp setup, pKVM, and any code that needs to know whether the kernel or hypervisor is executing at EL2.

## Risks
- The helpers encode subtle state transitions around boot mode and protected KVM; stale assumptions here can mis-detect EL2 availability after late initialization.
- The documented hypercall register clobbering means callers must not inline unsafe assumptions around x0-x18 preservation.

## Test/build signals
- Behavior changes with `CONFIG_KVM` and with build-context macros for VHE or nVHE objects.
- Compile-time `BUILD_BUG_ON` checks protect some misuse paths in non-hyp objects.
