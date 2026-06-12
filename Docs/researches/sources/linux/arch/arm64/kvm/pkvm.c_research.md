# Research: sources/linux/arch/arm64/kvm/pkvm.c

## Purpose
This file is the host-side pKVM control plane for arm64 KVM. It reserves hypervisor memory, creates and tears down protected hypervisor VM/vCPU objects, finalizes host privilege dropping into protected mode, and implements pKVM-specific stage-2 mapping bookkeeping for donated/shared guest pages.

## Important APIs/data structures
- `kvm_hyp_reserve()`: early boot reservation of EL2 memory for protected mode.
- `pkvm_init_host_vm()`, `pkvm_create_hyp_vm()`, `pkvm_create_hyp_vcpu()`, `pkvm_destroy_hyp_vm()`: lifecycle entry points for host-visible KVM objects backed by EL2 state.
- `pkvm_pgtable_stage2_*()` family: pKVM-specific stage-2 map/unmap/wrprotect/flush/young operations.
- `struct pkvm_mapping`: interval-tree node tracking host-side knowledge of shared or donated guest mappings.
- `kvm->arch.pkvm.*`: per-VM handle, protection mode, teardown memcaches, and creation state.
- `DEFINE_STATIC_KEY_FALSE(kvm_protected_mode_initialized)`: static branch flipped when host privileges are dropped.

## Control flow
- Boot-time setup starts in `kvm_hyp_reserve()`: it confirms protected mode, mirrors memblock regions into hyp-visible storage, computes required page counts, and reserves a physically contiguous EL2 memory region.
- `pkvm_init_host_vm()` reserves a hyp-side VM handle before the VM runs and records whether the VM is protected.
- `pkvm_create_hyp_vm()` serializes against memslot/config changes, allocates host PGD plus donated hyp metadata, and invokes `__pkvm_init_vm` in EL2.
- `pkvm_create_hyp_vcpu()` allocates per-vCPU hyp backing memory and finalizes the vCPU through `__pkvm_init_vcpu`.
- `finalize_pkvm()` runs at `device_initcall_sync`, hides hyp sections from kmemleak, then calls `pkvm_drop_host_privileges()` which invokes `__pkvm_prot_finalize` on each CPU and enables the protected-mode static key.
- Runtime stage-2 operations maintain an interval tree of `pkvm_mapping` objects. Protected VMs donate one page at a time; non-protected pKVM guests share page or PMD mappings. Destroy/unmap paths either reclaim donated pages or unshare host mappings through hyp calls.

## Dependencies
- EL2 call interface via `kvm_call_hyp_nvhe(...)`.
- Boot memory APIs: `memblock_phys_alloc()`, `for_each_mem_region`, memblock region copies into `kvm_nvhe_sym(...)`.
- KVM MMU and pgtable helpers such as `kvm_pgtable_stage2_pgd_size()`, `kvm_account_pgtable_pages()`, and `kvm_s2_mmu_to_kvm()`.
- Linux interval tree macros for `pkvm_mapping` storage.
- KVM locking: `slots_lock`, `arch.config_lock`, and `mmu_lock`.

## Integration points
- Hooks into KVM VM creation/finalization and stage-2 map management rather than acting as a standalone subsystem.
- Bridges host KVM objects to hyp-owned objects using opaque `pkvm_handle_t` handles.
- Coordinates with guest memory pinning/unpinning and dirty-accounting when reclaiming donated pages.
- Exposes `pkvm_force_reclaim_guest_page()` for forceful teardown/error handling paths.

## Risks
- The file assumes a strict sequencing between VM reservation, hyp object creation, and later teardown; partial failures leave cleanup paths responsible for unreserving hyp state.
- Protected guests only support page-granular `RWX` mappings here; callers requesting other shapes hit warnings or errors.
- Several pgtable operations (`free_unlinked`, `create_unlinked`, `split`) are explicitly unsupported and `WARN_ON_ONCE(1)`, so new generic MMU flows must not route here accidentally.
- Mapping consistency depends on the interval tree being updated in lockstep with successful hyp calls.
- Host privilege dropping is irreversible for the booted kernel instance; failures after partial setup would be serious.

## Test/build signals
- Build signals include successful linkage against nVHE/pKVM symbols and interval-tree helpers.
- Runtime logs from `kvm_hyp_reserve()` and `finalize_pkvm()` provide immediate boot-time evidence.
- Useful validation targets are protected VM creation/destruction, memslot teardown, page reclaim/unshare flows, and failure injection around hyp init calls.
- Warnings in unsupported pgtable helper paths are strong indicators that generic MMU code has started using a pKVM-incompatible path.
