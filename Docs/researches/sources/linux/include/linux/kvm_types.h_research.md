# Research: sources/linux/include/linux/kvm_types.h

## Purpose
`kvm_types.h` defines KVM's common scalar address types, cache structures, statistics layouts, forward declarations, and KVM-only export macros. It is the lightweight type layer included by both core and architecture-specific KVM headers.

## Important APIs/Data Structures
The key typedefs are `gva_t`, `gpa_t`, `gfn_t`, `hva_t`, `hpa_t`, `hfn_t`, and `kvm_pfn_t`. `INVALID_GPA` defines the invalid guest physical address sentinel. `struct gfn_to_hva_cache` caches guest physical to host virtual translations with a memslot generation. `struct gfn_to_pfn_cache` tracks active/valid GPA or HVA backed PFN mappings with a list node, `rwlock_t`, refresh mutex, kernel virtual address, and owning `struct kvm`. Optional `struct kvm_mmu_memory_cache` preallocates MMU objects. Generic VM/vCPU stats are represented by `struct kvm_vm_stat_generic` and `struct kvm_vcpu_stat_generic`.

## Control Flow
This file has no runtime flow beyond macros. KVM code allocates and refreshes the cache structures elsewhere, using generation fields to detect stale translations. Export macros expand differently depending on whether KVM is modular, split into submodules, or statically linked.

## Dependencies
It includes bit/export/types helpers and `<asm/kvm_types.h>` for architecture additions. Non-assembler users also get mutex and spinlock type definitions.

## Integration Points
`kvm_host.h` and architecture KVM headers consume these types throughout VM creation, guest memory translation, MMU allocation, and statistics reporting. `EXPORT_SYMBOL_FOR_KVM*` controls symbol visibility for KVM modules and submodules.

## Risks
Address-type confusion is a primary risk: GVA, GPA, GFN, HVA, HPA, and PFN values are intentionally distinct typedefs but share integer representations. Cache generation misuse can produce stale translations. Export macro changes can break modular KVM builds.

## Test/Build Signals
Compile coverage comes from every KVM build. Useful signals are modular and built-in KVM configurations, submodule builds using `KVM_SUB_MODULES`, guest-memory cache selftests, and KVM stats ABI checks.
