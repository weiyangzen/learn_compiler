# Research: sources/linux/drivers/firmware/efi/mokvar-table.c

## Purpose

This file validates, reserves, maps, exposes, and searches the Linux EFI Machine Owner Key variable configuration table. The table is an alternative to volatile EFI variables for passing MOK certificate stores from bootloader to kernel.

## Important APIs/Data Structures

- `efi_mokvar_table_init()` validates the packed sequence of `struct efi_mokvar_table_entry` records and reserves the backing memory.
- `efi_mokvar_entry_next()` iterates mapped entries until the sentinel.
- `efi_mokvar_entry_find()` searches by fixed-size entry name.
- `efi_mokvar_sysfs_read()` exposes entry data to CAP_SYS_ADMIN readers.
- `efi_mokvar_sysfs_init()` maps the validated table and creates `/sys/firmware/efi/mok-variables/` binary files.
- `struct efi_mokvar_sysfs_attr` tracks sysfs binary attributes on a list.

## Control Flow

Early init first requires an EFI memory map and a valid `efi.mokvar_table` address, verifies the table fits within one EFI descriptor, incrementally maps entry headers, enforces name termination, advances by variable data sizes, and stops only on a null-name/zero-size sentinel. Later sysfs init maps the whole table, creates the kobject, iterates entries, allocates bin attributes, and registers read-only files.

## Dependencies

It depends on EFI memory descriptor lookup/reservation, early and late memory mapping APIs, sysfs/kobject infrastructure, capabilities, slab allocation, and the MOK table ABI definitions.

## Integration Points

EFI early discovery sets `efi.mokvar_table`; this file makes it authoritative for MOK consumers and user-space diagnostics. Certificate-loading code can use `efi_mokvar_entry_find()`/iteration before or alongside ordinary EFI variable access.

## Risks

The table lacks a header size, so validation must infer size safely within one EFI memory descriptor. The code mutates the mapped name terminator during validation, which assumes writable mapping and packed layout. Sysfs init error paths do not fully unwind earlier created files, so partial exposure is possible on allocation failure.

## Test/Build Signals

Build signals include EFI MOK variable table support and sysfs. Runtime signals include reserved table memory, populated `/sys/firmware/efi/mok-variables/`, CAP_SYS_ADMIN-gated reads, and successful MOK certificate loading from table-backed entries.
