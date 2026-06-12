# Research: sources/linux/tools/testing/selftests/kvm/include/loongarch/kvm_util_arch.h

## Purpose
Supplies LoongArch architecture extension structs required by the common KVM utility object model.

## Important APIs/data structures
Empty `struct kvm_mmu_arch` and `struct kvm_vm_arch` placeholders.

## Control flow
No runtime behavior; these structs allow `struct kvm_mmu` and `struct kvm_vm` in `kvm_util.h` to compile for LoongArch.

## Dependencies
None beyond include guards.

## Integration points
Included by `kvm_util.h` through the architecture include path. It reserves per-architecture extension slots even when LoongArch currently needs no extra common state.

## Risks
Future LoongArch-specific VM/MMU state must be added here carefully because it changes structure layout used by utility implementation files.

## Test/build signals
Compile success of common KVM utilities on LoongArch is the primary signal.
