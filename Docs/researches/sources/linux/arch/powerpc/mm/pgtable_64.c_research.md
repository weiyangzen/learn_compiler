# Research: sources/linux/arch/powerpc/mm/pgtable_64.c

## Purpose
- Provides 64-bit-specific page-table helpers and exports runtime page-table geometry used across the PowerPC MM subsystem.
- Acts as the 64-bit strict-RWX dispatcher between radix and hash MMU implementations.

## Important APIs/Data Structures
- Exports many geometry globals such as `__pte_index_size`, `__pmd_table_size`, `__kernel_virt_start`, and `vmemmap` for use by low-level MM code and modules.
- `p4d_page()`, `pud_page()`, and `pmd_page()` translate 64-bit leaf or table entries back into backing `struct page` objects.
- `mark_rodata_ro()` and `mark_initmem_nx()` delegate hardening to radix or hash backends.

## Control Flow
- Most of the file is helper logic rather than an algorithmic pipeline: it exposes global page-table layout state and provides leaf-versus-table decoding for higher page-table levels.
- Strict-RWX calls first verify CPU support, then branch at runtime to either radix or hash-specific implementations.

## Dependencies
- Depends on 64-bit page-table formats, huge-vmap support decisions, and runtime MMU mode checks.
- Consumes backend helpers from the hash and radix MMU implementations without reimplementing them locally.

## Integration Points
- The exported globals are consumed by many 64-bit PowerPC subsystems, including ptdump, early MMU code, and memory-layout calculations.
- Shared walkers like `vmalloc_to_page()` and other page-table helpers rely on `p4d_page()` / `pud_page()` / `pmd_page()` correctly handling huge leaf entries.

## Risks
- Leaf decoding must stay aligned with huge-vmap and hugepage encoding rules; returning the wrong `struct page` for a leaf entry would corrupt higher-level walkers.
- The hardening entry points only warn when the CPU lacks `MMU_FTR_KERNEL_RO`; callers must tolerate that some machines cannot enforce read-only kernel mappings.

## Test/Build Signals
- This file is only meaningful on `CONFIG_PPC64` builds, especially `CONFIG_PPC_BOOK3S_64` for many of the exported globals.
- The many `EXPORT_SYMBOL` declarations are a strong build signal that these values are ABI-like within the architecture port.
- Runtime validation comes from successful module/users of the exported geometry and expected strict-RWX behavior on radix and hash systems.
