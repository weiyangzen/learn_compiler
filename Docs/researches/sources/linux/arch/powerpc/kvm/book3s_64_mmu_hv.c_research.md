# Research: sources/linux/arch/powerpc/kvm/book3s_64_mmu_hv.c

## Purpose
This file is the hash-MMU and HPT-management engine for Book3S HV KVM. It allocates and resets guest hash page tables, services HV hash page faults and MMIO fallback, maintains reverse mappings and dirty/reference tracking, supports HPT resizing and HPT file-descriptor export/import, and exposes hash-table debugfs state.

## Important APIs/data structures
Major APIs include `kvmppc_allocate_hpt()`, `kvmppc_set_hpt()`, `kvmppc_alloc_reset_hpt()`, `kvmppc_map_vrma()`, `kvmppc_book3s_hv_page_fault()`, `kvm_unmap_gfn_range_hv()`, `kvm_age_gfn_hv()`, `kvm_test_age_gfn_hv()`, `kvmppc_hv_get_dirty_log_hpt()`, `kvm_vm_ioctl_resize_hpt_prepare()`, `kvm_vm_ioctl_resize_hpt_commit()`, and `kvm_vm_ioctl_get_htab_fd()`. The core data structures are `struct kvm_hpt_info`, `struct revmap_entry`, and the temporary `struct kvm_resize_hpt`.

## Control flow
Initialization allocates an LPID space and later, per VM, an HPT plus reverse-map array. Guest faults enter `kvmppc_book3s_hv_page_fault()`: for radix guests it delegates away, otherwise it validates the recorded HPTE miss, resolves the guest physical address from the HPTE, distinguishes MMIO from RAM, faults in the host page, checks cacheability and permissions, then atomically rewrites the guest HPTE from absent to valid while linking it into the rmap chain. Aging and dirty-log retrieval walk rmap chains and HPTEs to clear R/C bits and propagate them into guest-visible state. Resizing stops vCPUs via `mmu_ready`, allocates a new HPT, rehashes bolted entries, pivots the active table, and frees the old one. HPT FD reads reconstruct the guest view of the hash table from real HPTEs plus `guest_rpte`.

## Dependencies
The file depends on the hash-MMU backend, hypervisor hcall helpers, reverse-map conventions shared with memslots, nested and radix helpers from `book3s_hv.h`, and generic KVM SRCU/mmu-notifier synchronization. Some logic is ISA-version-specific, especially HPTE format conversion on `CPU_FTR_ARCH_300`.

## Integration points
This file is the central HV backend for hash guests. It integrates with vCPU fault state recorded by real-mode/HV entry code, with memslot invalidation callbacks from generic KVM, with debugfs, with the VM ioctl layer for HPT management, and with `book3s_64_mmu_radix.c` through mode dispatch and shared aging/unmap hooks.

## Risks
The concurrency model is complex: HPTE locks, rmap locks, SRCU, `mmu_lock`, `mmu_setup_lock`, and `mmu_ready` all interact. Subtle ordering mistakes can corrupt the HPT or lose dirty/reference bits. The HPT resize path is especially fragile because it stops guest execution, rehashes state, and pivots live MMU roots.

## Test/build signals
Build coverage requires `CONFIG_KVM_BOOK3S_64_HV`. Runtime signals include successful hash guest boot, correct MMIO fallback, accurate dirty-log and aging behavior, working HPT resize ioctls, readable `htab` debugfs output, and functioning `KVM_GET_HTAB_FD` export/import paths. Separate validation is needed on pre-POWER9 and POWER9+ HPTE format paths.
