# Research: sources/linux/tools/testing/selftests/kvm/include/riscv/kvm_util_arch.h

## Purpose
Supplies RISC-V architecture extension placeholders for the common KVM utility structs.

## Important APIs/data structures
Empty `struct kvm_mmu_arch` and `struct kvm_vm_arch`.

## Control flow
No runtime flow; the header only satisfies type embedding in `struct kvm_mmu` and `struct kvm_vm`.

## Dependencies
None beyond include guards.

## Integration points
Included by `kvm_util.h` via arch-specific include resolution.

## Risks
Future RISC-V VM/MMU state additions affect common structure layout and must be coordinated with implementation files.

## Test/build signals
Common KVM utilities compiling for RISC-V is the relevant signal.
