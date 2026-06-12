# Research: sources/linux/tools/power/acpi/os_specific/service_layers/oslinuxtbl.c

## Purpose

`oslinuxtbl.c` implements Linux-specific ACPICA table acquisition for tools such as `acpidump`, using sysfs, EFI metadata, `/dev/mem`, and optional customized table directories.

## Important APIs and Data Structures

Primary exported APIs are `acpi_os_get_table_by_address()`, `acpi_os_get_table_by_name()`, and `acpi_os_get_table_by_index()`. Internal state includes `struct osl_table_info`, `gbl_table_list_head`, `gbl_rsdp`, `gbl_fadt`, `gbl_rsdt`, `gbl_xsdt`, and physical address globals for discovered tables.

## Control Flow

The service layer lazily initializes a table list, loads or finds the RSDP, determines whether XSDT can be used, lists BIOS and customized tables, and then services lookup by index, signature/instance, or physical address. It maps headers first, determines true table length, copies full tables into ACPICA-allocated buffers, and unmaps temporary mappings.

## Dependencies

It depends on ACPICA table definitions and utilities, Linux paths `/sys/firmware/acpi/tables`, `/sys/firmware/acpi/tables/dynamic`, `/sys/firmware/efi/systab`, and low-level memory mapping support from the OS service layer.

## Integration Points

This file is the operating-system backend behind acpidump's table options and summary dumping. It also cooperates with `osunixdir.c` for directory enumeration and `osunixmap.c`/`osunixxf.c` for memory mapping.

## Risks

Firmware table discovery is sensitive to permissions, secure boot/devmem restrictions, malformed firmware headers, duplicate SSDT instances, and the `acpi_gbl_do_not_use_xsdt`/`gbl_do_not_dump_xsdt` switches. Incorrect mapping length or address handling can produce truncated or invalid dumps.

## Test and Build Signals

Signals include successful acpidump retrieval by index, name, and address; correct handling of multiple SSDTs; graceful `AE_LIMIT` at the end of the table list; and operation on systems with sysfs ACPI tables, EFI RSDP discovery, and restricted `/dev/mem`.
