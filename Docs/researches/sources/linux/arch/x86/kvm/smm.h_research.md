# Research: sources/linux/arch/x86/kvm/smm.h

## Purpose
`smm.h` defines KVM’s x86 SMM save-state layouts, helper predicates, and public SMM entry/exit declarations. It is the structural contract that `smm.c` uses to serialize and restore guest architectural state.

## Important APIs/data structures
- `struct kvm_smm_seg_state_32` and `struct kvm_smram_state_32` describe the 32-bit SMM save-state image.
- `struct kvm_smm_seg_state_64` and `struct kvm_smram_state_64` describe the 64-bit/AMD64 save-state image.
- `union kvm_smram` provides the 512-byte raw buffer view used for guest memory I/O.
- Inline helpers: `kvm_inject_smi()` and `is_smm()`.
- Public declarations: `kvm_smm_changed()`, `enter_smm()`, `emulator_leave_smm()`, and `process_smi()`.

## Control flow
- In SMM-enabled builds, `kvm_inject_smi()` checks for emulated `MSR_IA32_SMBASE` support and then queues `KVM_REQ_SMI`; `is_smm()` checks `HF_SMM_MASK`.
- In non-SMM builds, `kvm_inject_smi()` returns `-ENOTTY` and `is_smm()` is always `false`, while `emulator_leave_smm()` is intentionally left to a stub elsewhere because it is used via function pointer.

## Dependencies
- Includes `linux/build_bug.h` and relies on x86/KVM core types for `struct kvm_vcpu` and emulator context declarations.
- Conditionalized on `CONFIG_KVM_SMM`.

## Integration points
- Shared by the SMM implementation and any callers that need to inject SMIs or query SMM state.
- The SMRAM layout definitions are consumed by guest-memory serialization logic in `smm.c`.

## Risks
- These packed layouts must exactly match architectural save-state offsets; any field drift would corrupt SMM entry/exit.
- Build-time stubs mean callers must handle `-ENOTTY` when SMM support is disabled.

## Test/build signals
- The file is designed for strict offset validation by `smm.c`.
- `CONFIG_KVM_SMM` split gives a clear build signal for whether full SMM support is present.
