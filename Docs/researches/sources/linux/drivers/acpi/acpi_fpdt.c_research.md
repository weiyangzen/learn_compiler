# Research: sources/linux/drivers/acpi/acpi_fpdt.c

## Purpose
This file parses the Firmware Performance Data Table (FPDT) and exposes boot, suspend, and resume timing records in sysfs, along with raw binary snapshots of the FBPT and S3PT subtables.

## Important APIs/Data Structures
It defines local structs mirroring FPDT subtable entries and performance records: `fpdt_subtable_entry`, `fpdt_subtable_header`, `resume_performance_record`, `boot_performance_record`, and `suspend_performance_record`. Global pointers `record_resume`, `record_suspend`, and `record_boot` reference mapped records. Sysfs attribute groups expose per-phase timing fields, and `BIN_ATTR(FBPT)` / `BIN_ATTR(S3PT)` expose raw subtables.

## Control Flow
`acpi_init_fpdt()` runs at `fs_initcall` time, looks up the FPDT ACPI table, creates `/sys/firmware/acpi/fpdt`, and walks each `fpdt_subtable_entry`. `fpdt_process_subtable()` validates the physical address, maps the subtable header to learn length, remaps the full subtable, iterates records, and creates the appropriate sysfs group when it sees resume, suspend, or boot records. It also installs a binary sysfs file whose backing `private` pointer is the mapped subtable.

## Dependencies
The file depends on ACPI table lookup and memory mapping, the ACPI kobject, sysfs groups/bin files, and architecture-specific address validation on x86 with 64-bit physical addresses.

## Integration Points
Userspace consumes the parsed timing counters from sysfs. Firmware integration is direct through the FPDT, FBPT, and S3PT layouts.

## Risks
Mapped subtable memory is intentionally retained for sysfs binary reads, so lifecycle management is important and error unwinding removes groups/bin files carefully. Duplicate records are tolerated with warnings. A malformed record length of zero is treated as fatal. The local code uses firmware-provided lengths and addresses, so table integrity is critical.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_FPDT`. Runtime checks include existence of `/sys/firmware/acpi/fpdt`, readable phase attributes, valid raw bin files, and proper behavior on platforms lacking FPDT, where init returns quietly without creating the kobject.
