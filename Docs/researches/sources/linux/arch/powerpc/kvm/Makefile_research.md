# Research: sources/linux/arch/powerpc/kvm/Makefile

## Purpose
This Makefile is the build composition map for PowerPC KVM. It decides which source files become part of the monolithic `kvm.o`, the PR and HV companion modules, and the built-in real-mode or entry-path objects required for 64-bit Book3S operation.

## Important APIs/data structures
The important objects are make variables: `common-objs-y`, `kvm-e500-objs`, `kvm-pr-y`, `kvm-hv-y`, `kvm-book3s_64-builtin-objs-*`, and `kvm-book3s_64-objs-*`. The file also sets `ccflags-y` include paths and disables `KASAN_SANITIZE` for 64-bit Book3S because large parts of KVM run in real mode.

## Control flow
The file first imports common KVM make rules from `virt/kvm/Makefile.kvm`, then declares object lists by architecture and mode. Config-specific variables append entry code, interrupt controllers, radix/HV pieces, TCE IOMMU support, or transactional memory helpers. Finally it wires those lists into `obj-*` assignments that determine which modules and built-in objects are emitted for each config symbol.

## Dependencies
Every dependency here is a build-time symbol, notably `CONFIG_KVM_BOOK3S_64`, `CONFIG_KVM_BOOK3S_64_HV`, `CONFIG_KVM_BOOK3S_64_PR`, `CONFIG_KVM_XICS`, `CONFIG_KVM_XIVE`, `CONFIG_SPAPR_TCE_IOMMU`, and `CONFIG_PPC_UV`. The file depends on include paths `virt/kvm` and `arch/powerpc/kvm` and on the external `Makefile.kvm` fragments.

## Integration points
This file is the bridge between `Kconfig` and the actual codebase. For the sources in this work item, it shows that `book3s.c` is shared across Book3S builds, `book3s_64_entry.o` is built in for 64-bit handlers, PR paths pull in `book3s_64_mmu*.o` or `book3s_32_mmu*.o`, HV pulls in both hash and radix MMU implementations, and `book3s_64_vio.o` appears only with `CONFIG_SPAPR_TCE_IOMMU`.

## Risks
Object-list mistakes create silent feature loss or duplicate symbol problems. The split between built-in real-mode code and module code is particularly sensitive on Book3S 64-bit, and the `KASAN_SANITIZE := n` rule is a correctness requirement rather than an optimization.

## Test/build signals
The strongest signal is that the intended object graph materializes in generated build logs for each configuration. Changes here should be validated with at least one Book3S PR build, one Book3S HV build, and one config enabling `SPAPR_TCE_IOMMU` and XICS/XIVE variants to confirm object selection matches expectations.
