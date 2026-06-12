# Research: sources/linux/drivers/firmware/efi/efi.c

## Purpose
This file is the generic EFI subsystem core. It owns global EFI state, command-line EFI options, sysfs registration under `/sys/firmware/efi`, generic EFI variable operations, config table parsing, memory descriptor lookup/reservation helpers, runtime workqueue setup, random-seed handoff, and EFI status conversion.

## Important APIs/Data Structures
Important exported/global objects include `struct efi efi`, `efi_mm`, `efi_rts_wq`, `efi_kobj`, and `efivar_ops_nh`. Key APIs include `efi_runtime_disabled()`, `efivars_generic_ops_register()`, `efi_find_mirror()`, `efi_mem_desc_lookup()`, `efi_mem_reserve()`, `efi_config_parse_tables()`, `efi_systab_check_header()`, `efi_systab_report_header()`, `efi_md_typeattr_format()`, `efi_mem_attributes()`, `efi_mem_type()`, `efi_status_to_err()`, and `efi_mem_reserve_persistent()`.

## Control Flow
Early parameters parse `noefi` and `efi=` options. `postcore_initcall(efipostcore_init)` creates the ordered runtime workqueue if runtime services are supported. `subsys_initcall(efisubsys_init)` creates EFI sysfs objects, registers variable operations/platform devices, loads optional SSDT overlays, and creates the efivarfs mount point. `efi_config_parse_tables()` walks firmware config tables, records known table addresses, seeds randomness, initializes memory attributes/TPM logs, reserves memreserve entries, applies runtime-properties masks, imports initrd info, and handles unaccepted memory.

## Dependencies
Dependencies include kobjects/sysfs, debugfs, platform devices, efivars, ACPI, memblock, reboot notifiers, random APIs, security lockdown, UCS-2 conversion, early memremap, and architecture-specific weak hooks for EFI attributes and memory reservation.

## Integration Points
All EFI feature files depend on the global `efi` state and helpers here. DMI, ESRT, BGRT, capsule, pstore, TPM, sysfb, and architecture runtime code consume table addresses or helper APIs. Userspace observes `/sys/firmware/efi`, `/sys/firmware/efi/efivars`, `systab`, `fw_platform_size`, and optional debugfs blobs.

## Risks
Global EFI state is initialized across multiple boot phases, so ordering matters. Firmware config tables are physical addresses that must be checked before use. Persistent memreserve updates can run after init and require atomic allocation/resource handling. EFI variable writes and SSDT loading have security and firmware-capacity implications.

## Test/Build Signals
Build requires `CONFIG_EFI`. Runtime signals include EFI version/vendor logs, config table summaries, `/sys/firmware/efi` creation, efivarfs mount point creation, runtime workqueue presence, correct `efi_status_to_err()` behavior in callers, and preserved random seed across kexec when configured.
