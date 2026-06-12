# Research: sources/linux/drivers/xen/xlate_mmu.c

## Purpose
Implements MMU helpers for Xen guests with auto-translated physical maps, including foreign GFN remapping, unmapping, ballooned-page mapping, and VMA PTE remapping.

## Important APIs/data structures
Key APIs are `xen_xlate_remap_gfn_array`, `xen_xlate_unmap_gfn_range`, `xen_xlate_map_ballooned_pages`, and `xen_remap_vma_range`. Important helpers/data structures include `xen_for_each_gfn`, `struct remap_data`, `setup_hparams`, `remap_pte_fn`, `unmap_gfn`, `struct map_balloon_pages`, and `struct remap_pfn`.

## Control flow
Foreign mapping walks destination pages in Xen-PFN-sized chunks, prepares `XENMEM_add_to_physmap_range` arrays, records per-GFN errors, and installs special PTEs on success. Unmapping iterates GFNs and issues `XENMEM_remove_from_physmap`. Balloon mapping allocates unpopulated pages, records their GFNs, vmaps them, and returns both GFN array and virtual address. `xen_remap_vma_range` applies existing pages from `vma->vm_private_data` across a VMA range.

## Dependencies
Depends on mm/vmalloc/page-table helpers, Xen memory hypercalls, `xen_alloc_unpopulated_pages`, `xen_free_unpopulated_pages`, Xen PFN/GFN translation macros, and balloon infrastructure.

## Integration points
Exported symbols are used by Xen grant, privcmd, or related memory-sharing paths that need to map foreign frames in translated guests, especially on ARM where privcmd needs built-in remap support.

## Risks
Errors can be partial: the hypercall may return success while individual frame errors are populated. Page count rounding must match `XEN_PFN_PER_PAGE`, and callers must provide VMA flags `VM_PFNMAP|VM_IO`. Balloon allocation/vmap failure must clean up pages and PFN arrays.

## Test/build signals
Build signal is successful Xen MMU helper compilation with translated-physmap configs. Runtime signals include correct per-frame error arrays, mapped count return, successful vmap of ballooned grant frames, and PTE installation verified through privcmd/grant users.
