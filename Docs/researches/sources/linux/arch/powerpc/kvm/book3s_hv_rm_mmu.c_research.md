# Research: sources/linux/arch/powerpc/kvm/book3s_hv_rm_mmu.c

## Purpose
This file provides real-mode MMU and hash-page-table hypercall handling for Book3S HV guests. It implements H_ENTER/H_REMOVE/H_BULK_REMOVE/H_PROTECT/H_READ/H_CLEAR_REF/H_CLEAR_MOD, real-mode page initialization helpers, HPTE invalidation helpers, reverse-map management, and the real-mode hash-fault classifier used to distinguish guest page faults from MMIO and host-paging cases.

## Important APIs/Data Structures
- `kvmppc_do_h_enter()` / `kvmppc_h_enter()`: create guest HPTEs and link them into reverse maps.
- `kvmppc_do_h_remove()` / `kvmppc_h_remove()` / `kvmppc_h_bulk_remove()`: remove one or more HPTEs and propagate R/C bits back into guest-visible state.
- `kvmppc_h_protect()`, `kvmppc_h_read()`, `kvmppc_h_clear_ref()`, `kvmppc_h_clear_mod()`: manipulate existing HPTE permissions and state.
- `kvmppc_add_revmap_chain()`, `remove_revmap_chain()`, `revmap_for_hpte()`: maintain reverse-map chains from host pages to guest HPTEs.
- `do_tlbies()` plus `global_invalidates()`: choose between local `tlbiel` and global `tlbie` flushes and apply POWER9 errata workarounds.
- `kvmppc_rm_h_page_init()`: real-mode implementation of H_PAGE_INIT copy/zero helpers for hash guests.
- `kvmppc_hv_find_lock_hpte()` and `kvmppc_hpte_hv_fault()`: locate a hash HPTE for a guest fault and decide whether to retry, emulate MMIO, reflect a guest fault, or exit to host virtual mode.
- `struct revmap_entry`, memslot `arch.rmap`, and `struct mmio_hpte_cache_entry`: core data structures for reverse mapping and fast MMIO-fault reuse.

## Control Flow
- H_ENTER validates page-size encodings, memslot visibility, and host PTE compatibility, then translates guest GPA to host PA where possible.
- It finds or locks a target HPTE slot, records guest-visible RPTE state in the reverse-map entry, links the HPTE into the backing-page reverse map, converts format for POWER9 when needed, and finally publishes the HPTE with the correct synchronization sequence.
- Removal and protection paths lock the HPTE, translate format if necessary, invalidate it if active, run the necessary TLB invalidation sequence, and merge hardware-updated R/C bits back into guest-visible state before unlocking.
- Bulk remove batches up to four removes to amortize TLB invalidation costs, then re-reads low words after flush to recover final R/C values.
- `global_invalidates()` determines whether local TLB invalidation is safe based on vcore residency and current real-vs-virtual mode, marking other CPUs’ `need_tlb_flush` masks when it chooses local-only invalidation.
- The page-init helpers resolve guest GPAs to HPAs under the MMU invalidate sequence lock, then zero or copy 4K pages directly in real mode.
- On hash guest faults, `kvmppc_hpte_hv_fault()` searches the HPT for the relevant HPTE, validates permissions/storage keys, detects emulated MMIO via storage-key encoding, caches MMIO translations, and tells the caller whether to retry, exit to host, or synthesize a guest fault.

## Dependencies
- Book3S hash MMU support, host PTE walkers, HPTE encoding helpers, and TLB invalidation primitives.
- KVM memslots, dirty-bit tracking, and MMU invalidation sequencing.
- POWER7/8/9-specific errata handling around TLBIE/ERAT/PMAO behavior.
- Real-mode-safe address translation helpers for vmalloc-backed metadata.

## Integration Points
- Real-mode syscall handling in `book3s_hv_rmhandlers.S` dispatches several hypercalls directly into this file.
- Virtual-mode fault handlers depend on `vcpu->arch.pgfault_*` state populated by `kvmppc_hpte_hv_fault()`.
- Dirty logging and MMIO emulation use the reverse-map and MMIO-update mechanisms maintained here.
- Nested virtualization and radix code bypass large parts of this file, but some helpers still interact with shared invalidation and dirty-map infrastructure.

## Risks
- Hash HPTE manipulation is heavily ordered and architecture-dependent. Incorrect lock/unlock or barrier placement can corrupt the guest HPT or lose hardware R/C updates.
- Reverse-map consistency is critical for invalidation and dirty tracking; broken chains can leave stale translations active.
- Real-mode page-init code writes host memory directly and depends on stable MMU invalidate sequencing.
- MMIO detection depends on reserved storage-key encodings inside absent HPTEs; any change to that convention affects fault classification.
- The code has multiple CPU-erratum workarounds that are easy to damage during cleanup because they look like optional slow paths.

## Test/Build Signals
- Compile-time signal: only relevant for Book3S HV hash-guest support; radix guests return `H_FUNCTION` or bypass much of this code.
- Functional signal: guest hash hypercalls, dirty logging, MMIO-on-hash, and H_PAGE_INIT behavior should work from real mode without forcing host fallback.
- Regression signal: stale TLB mappings, wrong R/C propagation, or MMIO faults delivered as normal page faults are direct indicators of breakage here.
