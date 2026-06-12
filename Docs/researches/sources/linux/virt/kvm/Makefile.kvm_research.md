# Research: sources/linux/virt/kvm/Makefile.kvm

## Purpose
Shared kbuild fragment listing common KVM objects used by architecture-specific KVM builds.

## Important APIs/data structures
Defines object lists for common KVM support such as async page fault, coalesced MMIO, binary stats, and dirty ring depending on config.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
Architecture KVM Makefiles include this fragment to add common objects under the right config conditions.

## Dependencies
Depends on kbuild variables and KVM config symbols from `virt/kvm/Kconfig`.

## Integration points
Prevents duplication of common KVM object selection across architectures.

## Risks
Object/config mismatches can omit required common functionality or include unsupported code.

## Test/build signals
KVM-enabled architecture build should compile the selected common objects exactly once.
