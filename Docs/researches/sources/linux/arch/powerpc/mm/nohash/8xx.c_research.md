# Research: sources/linux/arch/powerpc/mm/nohash/8xx.c

## Purpose
Implements nohash MMU mapping for 8xx processors using huge PTE encodings and a fixed mapped IMMR region instead of BATs or hashed page tables.

## Important APIs and Data Structures
- Main entry points are `v_block_mapped()`, `p_block_mapped()`, `MMU_init_hw()`, `mmu_mapin_immr()`, `mmu_mapin_ram()`, `mmu_mark_initmem_nx()`, `mmu_mark_rodata_ro()`, and `setup_initial_memory_limit()`.
- Internal helper `__early_map_kernel_hugepage()` creates huge kernel mappings at 16K, 512K, or 8M sizes.
- State includes `block_mapped_ram` and `immr_is_mapped`.

## Control Flow
The file first maps the IMMR fixmap region if needed, then maps RAM in ordered chunks, preferring 8M, 512K, and 16K huge encodings according to alignment. Initial lowmem is split between executable text regions and ordinary kernel regions, with later `mmu_mark_initmem_nx()` and `mmu_mark_rodata_ro()` remapping parts of the linear map to tighten execute/write permissions.

Address-translation helpers consult either the fixed IMMR window or the initial linear RAM window tracked by `block_mapped_ram`.

## Dependencies
Depends on memblock, hugepage/PTE helpers, fixmap constants, and `mmu_decl.h` declarations. Permission remapping also ties into strict RWX and TLB pinning helpers on some configurations.

## Integration Points
Supplies the nohash hooks consumed by 32-bit MM bring-up and by the shared `ioremap_32.c` block-mapping checks. Its remap helpers support late tightening of text/init/data permissions.

## Risks
The mapping code mixes several hugepage sizes and assumes precise alignment. Incorrect chunk ordering or remap boundaries would leave gaps in the linear map or apply executable permissions too broadly.

## Test and Build Signals
Built only on `CONFIG_PPC_8xx` via the nohash `Makefile`. Compile-time branches cover strict RWX, TLB pinning, and hugepage-clearing stubs for generic APIs.
