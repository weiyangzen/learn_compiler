# Research: sources/linux/drivers/acpi/tables.c

## Purpose
Handles early ACPI table discovery, reservation, parsing, override, and optional initrd-based table upgrade. It is the boot-time table plumbing that feeds later ACPI subsystem initialization.

## Important APIs/data structures
- Early storage:
  - `initial_tables[ACPI_MAX_TABLES]`
  - `acpi_apic_instance`
  - `acpi_verify_table_checksum`
- Parse/print APIs:
  - `acpi_table_print_madt_entry()`
  - `acpi_table_parse_entries_array()`
  - `acpi_table_parse_entries()`
  - `acpi_table_parse_madt()`
  - `acpi_table_parse()`
  - exported `acpi_table_parse_cedt()`
- Override/upgrade APIs:
  - `acpi_table_upgrade()`
  - `acpi_os_physical_table_override()`
  - `acpi_os_table_override()`
- Boot entry points:
  - `acpi_locate_initial_tables()`
  - `acpi_reserve_initial_tables()`
  - `acpi_table_init_complete()`
  - `acpi_table_init()`

## Control flow
- Early discovery:
  - `acpi_locate_initial_tables()` toggles ACPICA early checksum validation according to boot policy and calls `acpi_initialize_tables()` to fill `initial_tables`.
  - `acpi_reserve_initial_tables()` reserves discovered physical memory ranges with memblock.
- Parsing helpers:
  - `acpi_table_parse()` fetches a named table and passes it to a callback.
  - `acpi_table_parse_entries*()` fetch a table and iterate subtables, with special handling for selectable MADT instances.
  - `acpi_table_print_madt_entry()` is a decoder/logger for many MADT subtable types.
- Initrd table upgrade path under `CONFIG_ACPI_TABLE_UPGRADE`:
  - `acpi_table_upgrade()` scans initrd cpio entries under `kernel/firmware/acpi/`, validates signatures, lengths, and checksums, allocates reserved physical storage, and copies tables there in chunks.
  - `acpi_table_initrd_override()` matches existing tables by signature/OEM fields and offers newer replacements.
  - `acpi_table_initrd_scan()` installs unmatched supplemental physical tables.
- Custom DSDT override:
  - `acpi_os_table_override()` returns built-in replacement AML blobs for DSDT if configured, and taints the kernel when doing so.
- Completion:
  - `acpi_table_init_complete()` installs initrd tables and warns if firmware exposes multiple MADTs.
  - `acpi_table_init()` sequences locate plus completion.

## Dependencies
- ACPICA table APIs: `acpi_initialize_tables()`, `acpi_get_table()`, `acpi_put_table()`, `acpi_install_physical_table()`, `acpi_get_table_header()`.
- Boot memory and early-init infrastructure: memblock, initrd/earlycpio scanning, early remap helpers, kernel lockdown/security checks, kmemleak ignore.
- Architecture hooks such as `arch_reserve_mem_area()`.

## Integration points
- Supplies generic table parsing services used by architecture and subsystem probe code.
- Exposes OS override hooks that ACPICA calls during table load.
- Boot parameters:
  - `acpi_apic_instance=`
  - `acpi_force_table_verification`
  - `acpi_force_32bit_fadt_addr`
- Later probe code in `scan.c` and elsewhere relies on tables made discoverable here.

## Risks
- Table override is explicitly marked unsafe and taints the kernel.
- Early-boot memory handling for override tables is delicate; incorrect sizing or copy logic would corrupt firmware data before normal memory management is fully online.
- Multiple MADT support is quirk-oriented and depends on manual instance selection.
- Validation policy differs between early boot and later stages; bad firmware tables can slip further depending on boot parameters.

## Test/build signals
- Build signals:
  - broad `__init`/`__initdata` usage indicates early-boot-only lifetime.
  - `CONFIG_ACPI_TABLE_UPGRADE` and `CONFIG_ACPI_CUSTOM_DSDT` materially change behavior.
- Runtime signals:
  - logs early checksum policy, reserved table ranges, initrd override/install events, unknown or invalid override tables, and multiple-MADT firmware bugs.
