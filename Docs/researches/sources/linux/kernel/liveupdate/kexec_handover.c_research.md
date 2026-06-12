# Research: sources/linux/kernel/liveupdate/kexec_handover.c

## Purpose
`kexec_handover.c` implements Kexec Handover, a memory and metadata preservation layer used to carry selected state across a kexec boot. It manages preserved page tracking, preserved FDT subtrees, scratch memory, vmalloc preservation, incoming restoration, and kexec image handoff metadata.

## Important APIs and Data Structures
Major structures include `struct kho_out`, `struct kho_in`, `struct kho_radix_tree`, `struct kho_scratch`, serialized vmalloc chunks, and `union kho_page_info`. Exported APIs include `kho_is_enabled()`, radix add/delete/walk helpers, `kho_preserve_folio()`, `kho_preserve_pages()`, `kho_preserve_vmalloc()`, restore/unpreserve counterparts, `kho_alloc_preserve()`, `kho_unpreserve_free()`, `kho_restore_free()`, `kho_add_subtree()`, `kho_remove_subtree()`, `kho_retrieve_subtree()`, `is_kho_boot()`, `kho_memory_init()`, `kho_populate()`, `kho_fill_kimage()`, and `kho_locate_mem_hole()`.

## Control Flow
Early parameters configure KHO enablement and scratch sizing. Early memory setup either reserves scratch regions or revives incoming scratch and preserved memory. `fs_initcall(kho_init)` creates outgoing preserved metadata, debugfs state, and the root FDT. Runtime preservers add physical pages to the radix tree; the next kernel reads the FDT, reserves preserved memory, restores pages, and releases scratch safely.

## Dependencies
The file depends on memblock, CMA, page allocator internals, kexec file loading, libfdt, KASAN/vmalloc, kmemleak, early ioremap, and local debugfs/debug helpers.

## Integration Points
LUO uses `kho_alloc_preserve()`, subtree registration, and restore/free APIs. Kexec file loading receives the outgoing FDT and scratch segment through `kho_fill_kimage()`. Architecture setup feeds incoming FDT and scratch data to `kho_populate()`.

## Risks
Memory corruption is the primary risk: preserved pages must not overlap scratch, page metadata must be restored once, and memblock must avoid live state during early boot. Vmalloc restoration is limited to supported flags and node placement is not guaranteed.

## Test/Build Signals
Signals include `kho=`, `kho_scratch=`, KHO boot detection, FDT compatibility checks, scratch reservation failures disabling KHO, kexec metadata count logs, debugfs blobs, and tests preserving folios, contiguous pages, vmalloc areas, and LUO FDT subtrees across kexec.
