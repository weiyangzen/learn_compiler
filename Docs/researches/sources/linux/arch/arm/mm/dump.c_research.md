# Research: sources/linux/arch/arm/mm/dump.c

## Purpose
- Implements ARM kernel page-table dumping and writable-plus-executable checks for debugfs/ptdump consumers.

## Important APIs/Data Structures
- Address-range metadata `address_markers`, permission decoders `struct prot_bits`, and walk state `struct pg_state` / `struct pg_level`.
- Walker helpers `walk_pte`, `walk_pmd`, `walk_pud`, `walk_p4d`, `walk_pgd`, `ptdump_walk_pgd`, and formatting helpers `dump_prot`, `note_page`, `note_prot_wx`.
- Public integration functions `ptdump_initialize`, `ptdump_check_wx`, and init hook `ptdump_init`.

## Control Flow
- The walker traverses the live kernel page tables level by level, coalescing adjacent regions that share the same effective protections and annotating them with marker labels such as modules, vmalloc, fixmap, vectors, or KASAN shadow.
- Permission bits are decoded differently for PTEs versus section mappings, with architecture/version branches for classic ARM, ARMv6+, and LPAE descriptors.
- When W+X checking is requested, `note_prot_wx` flags non-read-only executable mappings, accumulates page counts, and emits a one-time warning tied to the offending address.

## Dependencies
- Depends on debugfs/seq_file infrastructure and ARM descriptor macros from `asm/page.h`, `asm/domain.h`, and `asm/ptdump.h`.
- Uses kernel virtual layout constants such as `MODULES_VADDR`, `FIXADDR_START`, `VECTORS_BASE`, and optional `KASAN_SHADOW_*`.

## Integration Points
- Registers as the ARM backend for generic page-table dump tooling and can be used by strict-RWX validation flows such as `arm_debug_checkwx()`.
- Its output helps validate mappings created by `mmu.c`, `ioremap.c`, `kasan_init.c`, and related early-MM code.

## Risks
- This is debug code, but stale descriptor decoding would mislead security and bring-up work by reporting the wrong permissions or memory type.
- The W+X check assumes ro/nx bit tables stay aligned with descriptor format changes across ARM MMU variants.

## Test/Build Signals
- Build requires debugfs/ptdump support.
- Runtime signals are debugfs output, W+X warnings, and any boot-time strict-RWX diagnostics that consume these helpers.
