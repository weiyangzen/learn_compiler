# Research: sources/linux/drivers/firmware/efi/libstub/unaccepted_memory.c

## Purpose

This file manages the EFI stub's unaccepted-memory bitmap for confidential-computing systems. It builds and publishes a table describing which physical ranges must be accepted before use, and provides helpers to accept tracked ranges later.

## Important APIs/Data Structures

- Global `unaccepted_table` points to `struct efi_unaccepted_memory`.
- `allocate_unaccepted_bitmap()` finds EFI `EFI_UNACCEPTED_MEMORY` descriptors, allocates a bitmap table, and installs `LINUX_EFI_UNACCEPTED_MEM_TABLE_GUID`.
- `process_unaccepted_memory()` marks aligned regions in the bitmap and immediately accepts fragments that cannot be represented.
- `accept_memory()` accepts and clears bitmap-covered ranges on demand.
- `arch_accept_memory()` is the architecture-specific primitive.

## Control Flow

Allocation first reuses an existing table if present and version 1, otherwise scans descriptors to find the unaccepted address span, rounds it to `EFI_UNACCEPTED_UNIT_SIZE`, allocates reclaim memory for the bitmap, initializes metadata, and installs the config table. Processing ranges handles small or unaligned spans by accepting them immediately, translates representable ranges to bitmap offsets, and sets bits. Later acceptance walks set bit ranges overlapping the requested range, calls the architecture accept primitive, and clears bits.

## Dependencies

It depends on EFI memory maps, Linux bitmap helpers, the unaccepted-memory table ABI, EFI config-table services, and architecture memory-acceptance support.

## Integration Points

x86 setup calls `allocate_unaccepted_bitmap()` before ExitBootServices and `process_unaccepted_memory()` while translating EFI memory descriptors into E820 RAM entries. The installed table is consumed by the kernel so unaccepted pages can be accepted lazily.

## Risks

Granularity is coarse, so unaligned fragments are accepted eagerly. Bitmap sizing must avoid overflow for sparse high physical address ranges. Existing table version mismatches are fatal for this feature. Calling `accept_memory()` without a valid table is a no-op, so callers must ensure allocation succeeded when unaccepted descriptors exist.

## Test/Build Signals

Build signals require `CONFIG_UNACCEPTED_MEMORY` paths and architecture `arch_accept_memory()`. Runtime signals include an installed unaccepted-memory EFI table, correct E820 RAM conversion, and successful boot on SEV-SNP/TDX-like systems without accepting all memory eagerly.
