# Research: sources/linux/drivers/firmware/efi/memattr.c

## Purpose

This core EFI file handles the UEFI Memory Attributes Table after the kernel has booted far enough to process EFI runtime mappings. It reserves the table early, validates descriptor compatibility, and applies tightened runtime memory permissions.

## Important APIs/Data Structures

- Global `efi_mem_attr_table` stores the physical table address discovered during EFI init.
- `efi_memattr_init()` maps the table early, validates version/descriptor size/entry count, reserves it with memblock, and sets `EFI_MEM_ATTR`.
- `entry_is_valid()` checks that a table descriptor is runtime code/data, aligned for the kernel page size, covered by a matching EFI memory-map descriptor, and derives its virtual address.
- `efi_memattr_apply_permissions()` maps the full table, detects BTI/forward-edge guard flags, and invokes an architecture permission setter for each valid entry.

## Control Flow

Early init only inspects the header enough to validate and reserve the table. Later, after EFI page tables and virtual addresses exist, the apply path maps the full table, iterates entries, validates each against the EFI memory map, optionally logs formatted descriptors, and calls the supplied permission function until an error occurs.

## Dependencies

It depends on EFI memory-map globals, memblock, early and normal memremap APIs, architecture page-size/alignment behavior, and an architecture-provided `efi_memattr_perm_setter` callback.

## Integration Points

Architecture runtime setup, such as RISC-V `efi_virtmap_init()`, calls `efi_memattr_apply_permissions()` after creating runtime mappings. The table refines permissions for EFI runtime code/data and can enable BTI-like protections when supported.

## Risks

Malformed firmware tables can overlap regions, use bad sizes, or contain too many entries; the file defensively rejects those cases. Permission tightening is skipped if the stub did not install usable virtual mappings. Applying permissions with large kernel pages can affect adjacent memory, so alignment validation is critical.

## Test/Build Signals

Build signals include EFI runtime support with memory-attributes handling. Runtime signals include `efi: memattr:` logs, `EFI_MEM_ATTR` flag state, successful runtime services after permission changes, and warnings for malformed firmware tables.
