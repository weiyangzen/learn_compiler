# Research: sources/linux/arch/powerpc/kvm/book3s_64_mmu_radix.c

## Purpose
This file implements the radix MMU backend for Book3S HV KVM. It provides guest-radix address translation and guest-memory copy helpers, allocates and tears down the host second-level radix page tables used for guests, instantiates mappings on faults, handles R/C updates, dirty logging, aging, and exposes radix page-table state through debugfs.

## Important APIs/data structures
Key APIs are `kvmhv_copy_from_guest_radix()`, `kvmhv_copy_to_guest_radix()`, `kvmppc_mmu_walk_radix_tree()`, `kvmppc_mmu_radix_xlate()`, `kvmppc_create_pte()`, `kvmppc_book3s_instantiate_page()`, `kvmppc_book3s_radix_page_fault()`, `kvm_unmap_radix()`, `kvm_age_radix()`, `kvmppc_hv_get_dirty_log_radix()`, `kvmppc_init_vm_radix()`, `kvmppc_radix_init()`, and `kvmppc_radix_exit()`. Important data structures include the guest process/partition radix tree layout, host `pgd/pud/pmd/pte` second-level page tables, and debugfs traversal state.

## Control flow
Translation can happen in two places. For guest virtual translation, `kvmppc_mmu_radix_xlate()` walks the guest process table and radix tree, then applies privilege and AMR/IAMR checks. For host second-level faults, `kvmppc_book3s_radix_page_fault()` validates the DSISR cause, resolves the fault GPA, handles secure-guest and MMIO cases, optionally services an R/C-bit fault, then calls `kvmppc_book3s_instantiate_page()` to fault in the host page and build a suitable 4K/2M/1G second-level entry with `kvmppc_create_pte()`. Unmap, age, and dirty-log paths walk the same second-level tables and clear or invalidate entries while issuing radix TLB/PWC flushes.

## Dependencies
The file depends on radix host primitives from `<asm/pgtable.h>` and `<asm/pte-walk.h>`, ultravisor and secure-guest helpers, pseries or bare-metal radix TLB invalidation helpers, and nested-rmap helpers from `book3s_hv.h`. It also assumes POWER9 radix geometry as encoded in `p9_supported_radix_bits`.

## Integration points
This file is selected by the HV backend when `kvm_is_radix(kvm)` is true. It plugs into the same generic dirty-log, unmap, and page-fault hooks that hash HV uses, and it exports debugfs state for the VM. The guest-memory copy helpers are also a support path for emulation and nested operations that need to access guest virtual addresses under radix.

## Risks
There are two separate page-table worlds here: the guest's own radix tables and the host-maintained second-level radix tables. Bugs can arise either in guest-walk validation or in host second-level table updates. Large-page promotion rules, dirty-logging downgrades, nested rmap propagation, and secure-guest shortcuts are all places where behavior can silently diverge from the expected hardware model.

## Test/build signals
Build coverage requires HV radix-capable systems and `CONFIG_KVM_BOOK3S_64_HV`. Runtime signals include successful radix guest boot, correct MMIO handling, proper large-page creation and teardown, valid dirty-log and aging behavior, functional secure-guest hooks where enabled, and readable `radix` debugfs output.
