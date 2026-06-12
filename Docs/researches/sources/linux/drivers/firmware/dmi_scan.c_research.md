# Research: sources/linux/drivers/firmware/dmi_scan.c

## Purpose
This file discovers SMBIOS/DMI firmware tables, decodes stable system identity fields, exposes raw DMI data through sysfs, and provides exported matching/query helpers used by platform quirks, drivers, and RAS reporting. It prefers EFI-provided SMBIOS3 and SMBIOS entry points when EFI config tables are available, with an optional legacy physical scan fallback.

## Important APIs/Data Structures
Key exported APIs include `dmi_setup()`, `dmi_check_system()`, `dmi_first_match()`, `dmi_get_system_info()`, `dmi_find_device()`, `dmi_get_date()`, `dmi_walk()`, `dmi_match()`, and the `dmi_memdev_*()` accessors. Important state includes `dmi_ident[]`, `dmi_devices`, `dmi_available`, `dmi_base`, `dmi_len`, `dmi_num`, `smbios_entry_point`, and the `dmi_memdev_info` array used to map SMBIOS memory-device handles to DIMM names, sizes, and types.

## Control Flow
`dmi_setup()` calls `dmi_scan_machine()`, which uses EFI table addresses or legacy scanning to find SMBIOS3 or legacy DMI entry points. Valid entry points initialize table metadata and invoke `dmi_walk_early(dmi_decode)`. `dmi_decode_table()` walks variable-length records defensively, stops on count, end marker, or table length, and calls decoders. Later `dmi_init()` creates `/sys/firmware/dmi/tables/smbios_entry_point` and `/sys/firmware/dmi/tables/DMI`.

## Dependencies
The file depends on Linux DMI definitions, EFI global table addresses, early DMI remap helpers from architecture code, memblock allocation via `dmi_alloc()`, random seeding, kobjects/sysfs, and unaligned access helpers.

## Integration Points
EFI discovery integrates with `efi.smbios` and `efi.smbios3`. Drivers consume exported DMI matching and device lookup helpers. CPER memory-error code uses `dmi_memdev_name()` to enrich DIMM error reports. Sysfs consumers read raw firmware tables under `/sys/firmware/dmi`.

## Risks
Firmware tables are untrusted and often malformed, so length validation and checksums are critical. UUID endianness depends on SMBIOS version. Memory-device sizing must handle sentinel values. In this source snapshot, there are visible duplicated lines in `dmi_format_ids()` and `dmi_matches()` that would be worth checking in a build-oriented pass.

## Test/Build Signals
Build coverage comes from DMI-enabled kernel configurations and arch-specific `dmi_early_remap()` implementations. Runtime signals are boot logs like `SMBIOS ... present`, sysfs table files, populated DMI IDs, and memory slot counts. Useful tests include booting with EFI SMBIOS3, legacy SMBIOS, malformed tables, and consumers calling exported match/walk helpers.
