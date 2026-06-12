# Research: sources/linux/arch/arm64/include/asm/kvm_pgtable.h

## Purpose
Defines the generic arm64 KVM page-table library contract used for hyp stage-1, guest stage-2, and pKVM ownership-tracking mappings, including entry encoding, walker interfaces, MM callbacks, and mapping/unmapping APIs.

## Important APIs/Data Structures
Important pieces include `kvm_pte_t`, physical-address encode/decode helpers, block-size helpers, `struct kvm_pgtable_mm_ops`, `enum kvm_pgtable_stage2_flags`, `enum kvm_pgtable_prot`, `enum kvm_pgtable_walk_flags`, `struct kvm_pgtable_visit_ctx`, `struct kvm_pgtable_walker`, `struct kvm_pgtable`, and APIs such as `kvm_pgtable_hyp_init/map/unmap/destroy`, `kvm_get_vtcr()`, `kvm_pgtable_stage2_init/map/unmap/wrprotect/relax_perms/flush/split/walk`, plus annotation and unlinked-tree helpers.

## Control Flow
The file starts with raw entry encoding rules, including LPA2- and 52-bit-aware address packing and invalid-PTE annotations used by pKVM. It then defines the callback-based memory-management and walker framework, with special RCU rules for host context versus hyp context. Finally it declares the page-table lifecycle and mutation APIs for both hyp stage-1 and guest stage-2 mappings, including special cases like unlinked trees, access-flag aging, permission relaxation, and annotation of ownership metadata.

## Dependencies
Depends on generic KVM host types, arm64 page-size configuration, CPU feature checks such as LPA2, and lower-level cache/TLB maintenance supplied through `mm_ops` callbacks.

## Integration Points
This is the shared substrate under arm64 KVM MMU code and pKVM memory ownership management. Host-side fault handlers, hyp mapping code, nested stage-2 helpers, and protected-VM page donation/reclaim all build on this interface.

## Risks
This header codifies the data structure invariants for KVM page tables. Bugs in entry encoding, invalid-PTE annotations, walker locking rules, or permission-update semantics can corrupt stage-2 mappings system-wide. The shared-vs-nonshared walker distinction is especially easy to misuse because RCU is unavailable in hyp.

## Test/Build Signals
Signals include passing KVM page-table unit tests and selftests, correct stage-2 aging/write-protect/relax-perms behavior, successful pKVM page ownership transitions, and stable guest execution across different page sizes and PARange configurations.
