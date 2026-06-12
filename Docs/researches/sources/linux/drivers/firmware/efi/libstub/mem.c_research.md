# Research: sources/linux/drivers/firmware/efi/libstub/mem.c

## Purpose

This file provides core EFI stub memory-map and page-allocation helpers. It retrieves boot memory maps with slack entries, allocates high or low pages with architecture alignment constraints, frees EFI page allocations, and avoids unsuitable memory ranges.

## Important APIs/Data Structures

- `efi_get_memory_map()` allocates `struct efi_boot_memmap` plus descriptor storage, optionally installs `LINUX_EFI_BOOT_MEMMAP_GUID`, and fills map key/descriptor metadata.
- `efi_allocate_pages()` allocates `EFI_LOADER_DATA` below a maximum address, using `efi_allocate_pages_aligned()` when architecture alignment exceeds EFI page size.
- `efi_free()` returns page allocations rounded to `EFI_ALLOC_ALIGN`.
- `efi_low_alloc_above()` scans conventional memory descriptors and allocates the lowest aligned usable address above a minimum.

## Control Flow

Memory-map retrieval first probes for size, allocates extra descriptor slack, optionally installs the config table before the final `GetMemoryMap()`, and returns ownership to the caller. Low allocation scans descriptors, skipping non-conventional memory, hot-pluggable memory, and soft-reserved memory when enabled, then uses `EFI_ALLOCATE_ADDRESS` on the first fitting aligned range.

## Dependencies

It depends on EFI boot services, descriptor helpers, `EFI_ALLOC_ALIGN`/`EFI_ALLOC_LIMIT` architecture settings, soft-reserve policy from the helper file, and aligned allocation support implemented elsewhere in libstub.

## Integration Points

Nearly every other EFI stub path depends on this file for safe allocations before `ExitBootServices()`. The boot memory map config table is consumed by later kernel EFI setup. Allocation choices affect kernel placement, FDT buffers, initrd buffers, zboot output, and unaccepted-memory bitmap setup.

## Risks

The memory map can change after allocations, so callers near `ExitBootServices()` must follow the correct no-allocation protocol. Alignment rounding must match free behavior or pages leak. Skipping soft-reserved/hot-pluggable memory is policy-sensitive. Installing the memory-map config table can itself perturb the map, which is why ordering matters.

## Test/Build Signals

Build signals include all EFI stub links resolving allocation helpers. Runtime signals include successful image/initrd/FDT allocation under fragmented memory maps, correct boot memory map handoff, and no `ExitBootServices()` failures caused by stale map keys.
