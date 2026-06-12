# Research: sources/linux/drivers/acpi/acpi_configfs.c

## Purpose
This file exposes a configfs interface for host-directed ACPI table loading and unloading. It is specifically aimed at runtime SSDT injection through `/config/acpi/table/...`.

## Important APIs/Data Structures
`struct acpi_table` wraps a `config_item`, a loaded `struct acpi_table_header *`, and the returned ACPI table index. The write/read handlers are `acpi_table_aml_write()` and `acpi_table_aml_read()`. Attribute helpers expose signature, length, revision, OEM fields, and compiler metadata. `acpi_table_group_ops` supplies item creation and drop behavior.

## Control Flow
Module init registers the `acpi` configfs subsystem and a default `table` group. Creating an item allocates a zeroed `struct acpi_table`. Writing to its binary `aml` attribute first checks `security_locked_down(LOCKDOWN_ACPI_TABLES)`, then rejects duplicate loads, length mismatches, and non-`SSDT` signatures. On success it duplicates the AML buffer and calls `acpi_load_table()`, saving the returned table index. Read paths fetch metadata from the loaded header. Deleting the item triggers `acpi_unload_table(table->index)` and releases the config item.

## Dependencies
The file depends on configfs, ACPI table load/unload helpers, and the Linux lockdown security hook.

## Integration Points
Userspace integrates through configfs. Firmware integration is indirect: loaded tables enter the ACPI namespace through `acpi_load_table()` and are removed through `acpi_unload_table()`.

## Risks
Only SSDTs are accepted, which is deliberate but means consumer expectations must match. `drop_item()` unconditionally unloads by saved index, so corrupted or partially initialized item state would be dangerous. The code keeps a duplicated header buffer per item until unload, which is fine but means large dynamic tables consume kernel memory.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_CONFIGFS`, which selects `CONFIGFS_FS`. Runtime signals include successful subsystem registration, visible configfs groups, rejection of invalid AML blobs, correct metadata reads, and proper table unload on item deletion.
