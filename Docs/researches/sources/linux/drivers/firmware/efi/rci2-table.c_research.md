# Research: sources/linux/drivers/firmware/efi/rci2-table.c

## Purpose

This file validates Dell Runtime Configuration Interface Table version 2 data advertised by EFI and exports the raw table through sysfs.

## Important APIs/Data Structures

- `struct rci2_table_global_hdr` models the packed RCI2 global header.
- Global `rci2_table_phys` is set by EFI table discovery and defaults to `EFI_INVALID_TABLE_ADDR`.
- `checksum()` computes the 16-bit checksum over odd or even table lengths.
- `efi_rci2_sysfs_init()` maps the header, validates `_RC_` signature, maps the full table, checks checksum, creates `/sys/firmware/efi/tables`, and registers admin-read-only `rci2`.

## Control Flow

Late init returns early if no table address exists. Otherwise it maps the header to read signature and length, remaps the full table, verifies checksum equals zero, creates the EFI tables kobject, attaches the mapped table to the binary attribute, and leaves it mapped for sysfs reads.

## Dependencies

It depends on EFI table discovery setting `rci2_table_phys`, memremap, kobject/sysfs support, and `BIN_ATTR_SIMPLE_ADMIN_RO` helpers.

## Integration Points

The exported binary file is intended for Dell platform tooling that understands RCI2. It shares the `/sys/firmware/efi/tables` namespace with other raw EFI table exports.

## Risks

Malformed lengths can cause mapping failures or checksum rejection. The kobject creation path owns a generic `tables` name and must coexist with other EFI table exporters. The mapped table is kept for sysfs lifetime without explicit teardown.

## Test/Build Signals

Runtime signals include presence of `/sys/firmware/efi/tables/rci2` on systems with a valid table and debug messages for missing, bad signature, bad length, or checksum failure. Build signal is successful EFI sysfs support compilation.
