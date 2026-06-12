# Research: sources/linux/tools/testing/selftests/kvm/include/s390/kvm_util_arch.h

## Purpose
Supplies s390x architecture extension placeholders for common KVM utility structures.

## Important APIs/data structures
Empty `struct kvm_mmu_arch` and `struct kvm_vm_arch`.

## Control flow
No runtime behavior.

## Dependencies
None beyond include guards.

## Integration points
Included by `kvm_util.h` for s390x builds, allowing common `struct kvm_vm` and `struct kvm_mmu` definitions to embed arch-specific state slots.

## Risks
Future s390x additions change the common structure layout and must be matched in utility implementation files.

## Test/build signals
Successful compilation of common KVM utilities on s390x validates this placeholder contract.
