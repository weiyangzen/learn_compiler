# Research: sources/linux/tools/testing/selftests/kvm/include/x86/kvm_util_arch.h

## Purpose
Defines x86-specific state embedded in the common KVM utility VM/MMU structures and overrides guest memory writes for forced emulation testing.

## Important APIs/data structures
`struct pte_masks`, `struct kvm_mmu_arch`, `struct kvm_vm_arch`, `is_forced_emulation_enabled`, `vm_arch_has_protected_memory()`, and `vcpu_arch_put_guest()`.

## Control flow
Common page-table helpers use `pte_masks`; VM setup stores GDT/TSS/IDT and protected-memory bits. Guest memory writes may execute normally or through forced-emulation-prefix instructions depending on configuration and random choice.

## Dependencies
Includes `kvm_util_types.h` and `test_util.h`; uses `KVM_FEP`, `LOCK_PREFIX`, and guest RNG declarations from x86/common contexts.

## Integration points
Included by `kvm_util.h` on x86 and used by confidential-computing, TDP, and forced-emulation tests.

## Risks
Macro depends on symbols defined elsewhere in x86 headers. Forced emulation paths intentionally perturb writes and can expose hidden assumptions.

## Test/build signals
x86 common utility build validates embedded state; forced-emulation tests validate alternate write paths.
