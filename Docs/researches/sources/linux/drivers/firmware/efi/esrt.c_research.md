# Research: sources/linux/drivers/firmware/efi/esrt.c

## Purpose
This file validates the EFI System Resource Table and exports firmware-update resource entries through `/sys/firmware/efi/esrt`. ESRT tells userspace which system firmware components can accept UEFI capsule updates.

## Important APIs/Data Structures
Key structures are `struct efi_system_resource_table`, `struct efi_system_resource_entry_v1`, `struct esre_entry`, and `struct esre_attribute`. Public init API `efi_esrt_init()` validates and reserves the physical table. `esrt_sysfs_init()` maps it and creates sysfs objects.

## Control Flow
`efi_esrt_init()` checks EFI table availability, validates the ESRT address against the EFI memory map, reads the header, supports only resource version 1, caps entry count at 128, checks that entries fit in one memory map entry, records `esrt_data`/size, and reserves boot-services data. `device_initcall(esrt_sysfs_init)` maps the saved table, creates `/sys/firmware/efi/esrt`, top-level attributes, an `entries` kset, and one `entryN` kobject per resource.

## Dependencies
Dependencies include EFI config table parsing, EFI memory descriptor lookup, early and late memremap, memblock/EFI reservation, kobjects/ksets/sysfs, and firmware kobject hierarchy from `efi.c`.

## Integration Points
`efi-init.c` calls `efi_esrt_init()` during early EFI setup. Capsule update tools read ESRT sysfs files to decide what firmware updates apply. The table address is discovered by `efi_config_parse_tables()` in `efi.c`.

## Risks
The table is firmware-controlled and physically located, so memory-map validation and size checks are critical. Only ESRT version 1 is supported. Sysfs initialization depends on `efi_kobj` already existing and on the early validation having saved a nonzero data range.

## Test/Build Signals
Build is controlled by `CONFIG_EFI_ESRT`. Runtime signals include `Reserving ESRT space...`, `/sys/firmware/efi/esrt/fw_resource_count`, and populated `entries/entryN` attributes. Malformed tables should log validation errors and skip sysfs export.
