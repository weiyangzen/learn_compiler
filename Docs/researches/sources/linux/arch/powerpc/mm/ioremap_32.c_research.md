# Research: sources/linux/arch/powerpc/mm/ioremap_32.c

## Purpose
Implements the 32-bit PowerPC backend for `ioremap`, including early-boot fallback mapping below the slab/vmalloc bring-up point and special handling for ISA space and block-mapped regions.

## Important APIs and Data Structures
- Exports `ioremap_wt()`, `__ioremap_caller()`, and `iounmap()`.
- Uses `ioremap_bot` as a descending early allocator and block-map probes `p_block_mapped()` / `v_block_mapped()`.
- Depends on `generic_ioremap_prot()` and `generic_iounmap()` once slab/vmalloc are available.

## Control Flow
`__ioremap_caller()` first translates low ISA addresses, page-aligns the request, rejects zero-length mappings, and, after `mem_init()`, warns and rejects attempts to remap regular RAM. It then returns an existing block mapping if possible, otherwise uses the generic vmalloc-based mapper once the allocator is live; before that point it warns, maps directly with `early_ioremap_range()`, and consumes virtual space downward from `ioremap_bot`.

`iounmap()` is a no-op for BAT/TLBCAM/LTLB-backed block mappings and otherwise delegates to generic unmap.

## Dependencies
Depends on `mmu_decl.h` for block-mapped translation helpers, generic IO/vmalloc infrastructure, `high_memory` and `page_is_ram()` for RAM rejection, and the shared `early_ioremap_range()` helper.

## Integration Points
This is the actual implementation reached by all 32-bit `ioremap*` variants. It interacts with architecture lowmem block mappings and the generic vmalloc/ioremap layer depending on boot stage.

## Risks
The early path is intentionally limited and warns if regular `ioremap()` is used before `early_ioremap()`. Incorrect RAM-detection or overlap handling could produce aliases over active RAM, while mishandling block-mapped regions would cause double-unmap warnings or stale aliases.

## Test and Build Signals
`ioremap_wt()` and `iounmap()` are exported. The file’s behavior changes based on whether `slab_is_available()` has become true and whether crash-dump support disables RAM-remap checks.
