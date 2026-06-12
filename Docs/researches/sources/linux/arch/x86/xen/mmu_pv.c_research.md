# Research: sources/linux/arch/x86/xen/mmu_pv.c

## Purpose
Implements the full Xen PV MMU backend for x86. It owns PFN<->MFN-aware page-table encoding, page-table pin/unpin logic, early boot page-table grafting, lazy multicall-based MMU updates, contiguous-memory exchange, fixmap behavior, and many `pv_ops.mmu` hooks.

## Important APIs/Data Structures
- PFN/MFN conversion helpers such as `pte_mfn_to_pfn()`, `pte_pfn_to_mfn()`, `xen_make_pte()`, and `xen_pte_val()`.
- Page-table pinning machinery: `xen_pgd_walk()`, `xen_pin_page()`, `xen_pgd_pin()`, `xen_mm_pin_all()`, and the matching unpin paths.
- Early boot setup: `xen_setup_machphys_mapping()`, `xen_setup_kernel_pagetable()`, `xen_pagetable_init()`, `xen_relocate_p2m()`, and `xen_reserve_special_pages()`.
- Runtime MMU updates: `xen_set_pte/pmd/pud/p4d`, lazy MMU mode entry/flush/leave, `xen_remap_pfn()`, `xen_create_contiguous_region()`, and `xen_destroy_contiguous_region()`.
- Shared state such as per-CPU `xen_cr3`, `xen_current_cr3`, and the `xen_struct_pages_ready` static key.

## Control Flow
PV boot installs early `pv_ops.mmu` hooks in `xen_init_mmu_ops()`, then `xen_pagetable_init()` builds working page tables, converts the p2m mapping into a vmalloc-backed tree, rebuilds the Xen-visible MFN list list, remaps E820-conflicted memory, and finalizes the p2m/shared-info view. After allocators and `struct page` are available, `xen_after_bootmem()` marks initial page tables pinned and enables the normal runtime pinning model. At runtime, MMU updates go through direct hypercalls or multicall batches depending on lazy mode; process `mmap` entry/exit pins or unpins page tables so Xen can trust them; DMA/balloon use cases can exchange scattered pages for contiguous extents and back.

## Dependencies
- Deeply tied to Xen multicall/MMU hypercalls, PFN/MFN translation from `p2m.c`, and x86 paging internals.
- Uses generic x86 paravirt structures, memblock, crash dump helpers, swiotlb, E820 remap logic, and tracing.

## Integration Points
- Supplies most `pv_ops.mmu` implementations for Xen PV guests.
- Depends on `multicalls.c` for batching and on `p2m.c` for PFN/MFN state.
- Coordinates with process lifecycle through `enter_mmap`/`exit_mmap`.
- Exported helpers like `xen_remap_pfn()` are used by other Xen/user mapping paths.

## Risks
- This file is both early-boot and runtime critical; ordering bugs can brick PV boot.
- Pinning correctness is central to Xen's page-table safety model, especially with split PTE locks and lazy MMU batching.
- Many error paths are `BUG()` because once PV MMU state diverges from Xen, recovery is not practical.
- The contiguous-memory exchange path temporarily zaps mappings and depends on correct rollback if Xen cannot satisfy the request.

## Test/Build Signals
- Built only with `CONFIG_XEN_PV`, and the Makefile disables stack protector for it.
- Many `trace_xen_mmu_*` hooks indicate expected dynamic tracing/diagnostics support.
- Successful PV guest boot, fork/exec/mmap activity, suspend/resume, DMA contiguous allocation, and grant/user remap paths collectively validate this file.
