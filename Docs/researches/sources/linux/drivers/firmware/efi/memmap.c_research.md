# Research: sources/linux/drivers/firmware/efi/memmap.c

## Purpose

This file provides common kernel-side EFI memory-map mapping and unmapping helpers. It transitions the EFI memory map from early fixmap-style mappings to a persistent late `memremap()` mapping used by runtime EFI code.

## Important APIs/Data Structures

- `__efi_memmap_init()` maps a physical EFI memory map using early or late mapping APIs and fills `efi.memmap`.
- `efi_memmap_init_early()` initializes the early map and clears late flags.
- `efi_memmap_unmap()` tears down the active early or late mapping and clears `EFI_MEMMAP`.
- `efi_memmap_init_late()` remaps the same map through `memremap()` after vmalloc is available, preserving descriptor size/version.

## Control Flow

Initialization chooses `early_memremap()` unless `EFI_MEMMAP_LATE` is set, validates the mapping, computes descriptor count/end, stores metadata, and sets the global EFI flag. Late remapping expects the early map to have been unmapped and copies descriptor metadata from the previous map state. Unmapping chooses the matching unmap API based on flags.

## Dependencies

It depends on global `efi` state, EFI memory-map data structs, memblock/early_ioremap/memremap APIs, and architecture EFI headers.

## Integration Points

Architecture EFI init code uses the early map during boot discovery, then runtime setup uses the late map so helpers like `efi_mem_desc_lookup()` and runtime permission code can operate for the life of the kernel.

## Risks

Calling late init before unmapping early state triggers warnings and can leak scarce early mapping slots. Descriptor size/version must remain consistent across remaps. Mapping failure disables later EFI memory-map consumers.

## Test/Build Signals

Build signals include common EFI core compilation. Runtime signals include `EFI_MEMMAP` flag state, absence of early mapping leaks, successful soft-reserve/resource setup, and working EFI memory descriptor lookups after late init.
