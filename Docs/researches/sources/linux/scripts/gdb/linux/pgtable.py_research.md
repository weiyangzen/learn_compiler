# Research: sources/linux/scripts/gdb/linux/pgtable.py

## Purpose
`pgtable.py` provides an x86 GDB command, `translate-vm`, that walks the active page-table hierarchy for a virtual address and prints decoded entries at each level.

## Important APIs/Data Structures
The file defines `Cr3` for CR3 decoding and `PageHierarchyEntry` for page-table entries. Helpers include `page_mask()`, `_page_offset_base()`, `is_bit_defined_tupled()`, `content_tupled()`, and `entry_va()`. `PHYSICAL_ADDRESS_MASK` masks physical address bits from entries.

## Control Flow
`TranslateVM.invoke()` parses a virtual address, reads `$cr3` and `$cr4`, selects 4- or 5-level paging using CR4.LA57, prints CR3 details, and repeatedly calls `next_entry()` until it reaches a non-present entry or a leaf page. Each `PageHierarchyEntry` reads eight bytes from inferior memory and decodes access, cache, dirty, page-size, PAT, protection-key, and execute-disable bits.

## Dependencies
The module depends on GDB register access, inferior memory reads, `linux.utils.is_target_arch()`, and the `page_offset_base` symbol. It assumes x86 page-table entry encoding and little-endian reads.

## Integration Points
`vmlinux-gdb.py` loads the command with other Linux helpers. It is independent of `mm.py` but complements its address conversion commands.

## Risks
The command is architecture-limited and uses host-side memory reads through the direct map. Non-x86 targets, missing `page_offset_base`, inaccessible physical memory, or nonstandard paging modes can fail. The architecture check tests `"x86"`, while other helpers often check `"x86_64"`/`"x86-64"`.

## Test/Build Signals
Validation is interactive: run `translate-vm <address>` for known mapped and unmapped virtual addresses, and compare physical addresses and present/page-size bits against kernel page-table dumps or manual CR3 walks.
