# Research: sources/linux/arch/arm64/lib/mte.S

## Purpose
This file implements ARM64 Memory Tagging Extension primitives for clearing, copying, saving, and restoring allocation tags associated with pages and user buffers.

## Important APIs/Data Structures
The APIs are `mte_clear_page_tags`, `mte_zero_clear_page_tags`, `mte_copy_page_tags`, `mte_copy_tags_from_user`, `mte_copy_tags_to_user`, `mte_save_page_tags`, and `mte_restore_page_tags`. The key data concept is the hardware tag granule size discovered from `GMID_EL1`, plus page-sized tag storage blocks.

## Control Flow
The helpers first derive the multitag transfer size, then iterate across a page using `stgm`/`ldgm`. User-copy helpers translate between user memory bytes and tag storage while using `USER(...)` fixups for faults. Save/restore helpers aggregate 16 tag values at a time into 64-bit storage words and replay them back into tagged memory.

## Dependencies
It depends on ARM64 MTE and uaccess headers, page constants, and system register access. The object is built only with `CONFIG_ARM64_MTE` in [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This file is consumed by higher-level MM code such as [`sources/linux/arch/arm64/mm/copypage.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/copypage.c) and [`sources/linux/arch/arm64/mm/fault.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/fault.c) for tagged page allocation, copying, and fault-time recovery.

## Risks
The biggest risks are tag-granule arithmetic mistakes, user-fault fixup errors, and mismatches between page data operations and page tag operations. Because tags are metadata with security meaning, silent partial copies are particularly dangerous.

## Test/Build Signals
Signals include conditional build success under `CONFIG_ARM64_MTE`, correct tag persistence through save/restore and page copy operations, and proper fault handling in the user tag-copy helpers.
