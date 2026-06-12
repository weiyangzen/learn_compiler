# Research: sources/linux/drivers/firmware/efi/libstub/alignedmem.c

## Purpose
This file provides an EFI stub allocator helper that returns page allocations aligned to architecture requirements while keeping the allocation below a caller-provided maximum address.

## Important APIs/Data Structures
The sole API is `efi_allocate_pages_aligned(size, addr, max, align, memory_type)`. It uses EFI boot services `allocate_pages` and `free_pages`, `EFI_ALLOC_ALIGN`, `EFI_ALLOC_LIMIT`, and EFI page-size arithmetic.

## Control Flow
The function clamps `max`, raises `align` to at least `EFI_ALLOC_ALIGN`, rounds size, over-allocates by slack pages using `EFI_ALLOCATE_MAX_ADDRESS`, aligns the returned base, and frees unused leading and trailing slack pages. On success, `*addr` receives the aligned allocation base.

## Dependencies
Dependencies include EFI boot service call wrappers, architecture EFI allocation constants, and stub headers. It runs in the EFI boot-services environment before `ExitBootServices()`.

## Integration Points
Other EFI stub code uses this helper for kernel image, initrd, decompressor, or firmware data allocations that require stronger alignment than ordinary EFI page allocation.

## Risks
The slack calculation assumes alignment is a multiple of EFI page size. Incorrect max/align values can cause allocation failure or unusable low memory. Freeing slack must avoid releasing the aligned range.

## Test/Build Signals
Build is through `libstub/Makefile` as `alignedmem.o`. Runtime signals are successful aligned allocations during EFI boot on architectures using this helper. Tests should verify returned address alignment and max-address bounds.
