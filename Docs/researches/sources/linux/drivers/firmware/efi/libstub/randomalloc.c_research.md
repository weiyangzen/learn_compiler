# Research: sources/linux/drivers/firmware/efi/libstub/randomalloc.c

## Purpose

This file chooses randomized EFI memory allocations from suitable memory-map slots. It is used for physical KASLR and zboot/kernel placement while respecting alignment, allocation bounds, soft-reserve policy, and reliable-memory preference.

## Important APIs/Data Structures

- `get_entry_num_slots()` counts aligned allocation positions in one EFI memory descriptor.
- `MD_NUM_SLOTS(md)` reuses descriptor `virt_addr` as temporary slot-count storage.
- `efi_random_alloc()` scans the memory map, counts total and `EFI_MEMORY_MORE_RELIABLE` slots, chooses a target slot from a 32-bit seed, and allocates it with `EFI_ALLOCATE_ADDRESS`.

## Control Flow

The function retrieves the memory map, raises alignment to `EFI_ALLOC_ALIGN`, avoids address zero, rounds size, and records candidate slot counts per conventional descriptor. If any mirrored/reliable slots exist, it restricts the population to those. It maps the random seed into `[0,total_slots)`, walks descriptors to the selected slot, computes the target address, and requests that exact address from firmware.

## Dependencies

It depends on EFI memory-map helpers, log2 alignment utilities, soft-reserve policy, EFI boot services, and descriptor attributes such as conventional, hot-pluggable, specific-purpose, and more-reliable memory.

## Integration Points

`efi_kaslr_relocate_kernel()` and `efi_zboot_entry()` rely on this allocator for randomized image placement. x86 decompression also uses it for the decompressed kernel allocation. Its output directly affects physical KASLR entropy and placement compatibility.

## Risks

If no suitable slots exist, the arithmetic still computes a target from zero total slots poorly unless later allocation fails; callers must handle failure. Reusing `virt_addr` is safe only before runtime virtual-map construction. Alignment and bounds mistakes reduce entropy or can select unusable memory. Firmware may fail exact-address allocation after the map snapshot changes.

## Test/Build Signals

Build signals include KASLR-enabled EFI stub links. Runtime signals are successful randomized allocation under varied memory maps, fallback logs when allocation fails, and no use of soft-reserved/hot-pluggable memory when policy excludes it.
