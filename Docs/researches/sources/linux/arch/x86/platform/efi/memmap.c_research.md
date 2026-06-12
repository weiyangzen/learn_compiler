# Research: sources/linux/arch/x86/platform/efi/memmap.c

## Purpose
`memmap.c` manages allocation, installation, freeing, counting, and insertion of EFI memory maps on x86 across early-boot and post-slab phases.

## Important APIs/data structures
- `struct efi_memory_map_data`: carrier for physical map location, size, descriptor size/version, and allocation flags.
- `efi_memmap_alloc()`: allocates storage using memblock early or page allocator late.
- `efi_memmap_install()`: swaps `efi.memmap` to a new map and frees the old one.
- `efi_memmap_split_count()` and `efi_memmap_insert()`: helpers for splitting descriptors around an inserted attribute range.

## Control flow
Allocation chooses memblock or slab-backed pages depending on `slab_is_available()`. Installation unmaps the current memmap, initializes the new one unless paravirtual EFI is active, and frees the previous backing store. Split/count helpers compute how many extra descriptors a range insertion needs and then rewrite the descriptor stream accordingly.

## Dependencies
It depends on the generic EFI memmap initialization/unmap helpers, memblock, page allocation, and range/descriptor definitions from the EFI core.

## Integration points
This file underpins higher-level EFI code in `efi.c` when invalid entries are removed, runtime maps are rebuilt, or new attributes must be reflected in the memmap.

## Risks
Descriptor splitting is boundary-sensitive and must stay page-aligned. Any arithmetic mistake would corrupt the firmware memory map passed back into runtime services.

## Test/build signals
Runtime failure paths return `-ENOMEM` or mapping-init errors. There are no local initcalls; coverage is indirect through callers in the broader EFI initialization flow.
