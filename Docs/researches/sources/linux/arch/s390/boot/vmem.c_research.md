# Research: sources/linux/arch/s390/boot/vmem.c

## Purpose
This file builds the decompressed kernel's initial page tables and related address-space state. It maps lowcore, the identity/direct map, the relocated kernel image, amode31 memory, absolute lowcore, the memcpy real area, and optional KASAN shadow space, then installs the resulting ASCEs into lowcore and init_mm.

## Important APIs/Data Structures
The main exported function is setup_vmem, and the key preserved output is s390_invalid_asce. Important internal mechanisms include enum populate_mode, boot_crst_alloc, boot_pte_alloc, resolve_pa_may_alloc, the pgtable_* population helpers, __virt_to_kpte, and the KASAN shadow helpers when CONFIG_KASAN is enabled. The file also aliases init_mm, swapper_pg_dir, and invalid_pg_dir through offsets stored in struct vmlinux_info.

## Control Flow
setup_vmem first marks online memory no-dat, temporarily swaps init_mm.pgd to a physical address, initializes the top-level region tables, maps lowcore with 4K pages before identity mapping to avoid large-page conflicts at address 0, then maps usable identity ranges, the relocated kernel image beyond TEXT_OFFSET, amode31 direct memory, absolute lowcore, and the memcpy real page. If KASAN is enabled it builds zero-shadow tables and selectively populates mapped or shallow shadow regions. Finally it writes kernel and user ASCEs into lowcore and restores init_mm.pgd as a virtual pointer.

## Dependencies
It depends on physmem range and allocator services, machine and facility queries for EDAT capabilities, lowcore and ASCE register interfaces, preserved vmlinux offsets, and KASAN support definitions when enabled.

## Integration Points
startup.c calls setup_vmem after relocation fixups but before copying bootdata, because init_mm and related .bss state become usable only after this mapping exists. Later kernel code relies on the exact ASCE values, page-table roots, and identity-base assumptions established here.

## Risks
This file is extremely sensitive to ordering, alignment, and hardware paging capabilities. A wrong populate mode, incorrect physical address translation, or bad large-page decision can create silent aliasing or faults very early. KASAN adds another layer of complexity because zero shadow and shallow shadow mappings must align with the real mapping plan.

## Test/Build Signals
The boot_debug population traces are an important runtime signal, especially for identity and KASAN mappings. Successful transition into the decompressed kernel with working direct map, lowcore prefixing, and expected ASCE register contents is the real end-to-end validation.
