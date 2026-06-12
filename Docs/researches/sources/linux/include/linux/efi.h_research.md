# Research: sources/linux/include/linux/efi.h

## Purpose
Defines the kernel-wide EFI/UEFI interface: status codes, table layouts, GUID constants, runtime service function types, memory map descriptors, EFI variable helpers, capsule update interfaces, and runtime-call scaffolding.

## Important APIs/Data Structures
Key types include `efi_status_t`, `efi_guid_t`, `efi_table_hdr_t`, `efi_memory_desc_t`, `efi_capsule_header_t`, `efi_runtime_services_t`, `efi_system_table_t`, `efi_memory_map`, `efi_memory_attributes_table_t`, `efivar_operations`, `efivars`, `efi_runtime_work`, and Linux-specific EFI handoff records such as `linux_efi_random_seed`, `linux_efi_memreserve`, `linux_efi_coco_secret_area`, and `linux_efi_initrd`. Important APIs include EFI memory map initialization/lookups, `efi_config_parse_tables()`, EFI variable accessors, capsule support functions, secure boot probing through `efi_get_secureboot_mode()`, and `efi_call_virt_pointer()`.

## Control Flow
Boot code initializes `efi`, parses config tables by GUID, installs the memory map, and may enter virtual runtime mode. Runtime service callers go through function pointers in `struct efi` or `efivar_operations`; architecture code wraps calls with setup, flag checking, and teardown. Capsule update and variable flows validate metadata, route through runtime services, and use config flags to compile stubs when EFI features are disabled.

## Dependencies
Depends on kernel base types, UUID/GUID handling, procfs, pstore, reboot, RTC, ranges, PFN/page definitions, `asm/page.h`, and many configuration symbols including `CONFIG_EFI`, `CONFIG_X86`, `CONFIG_EFI_ESRT`, `CONFIG_EFI_CAPSULE_LOADER`, `CONFIG_EFI_EMBEDDED_FIRMWARE`, `CONFIG_LOAD_UEFI_KEYS`, and `CONFIG_XEN_EFI`.

## Integration Points
Integrates firmware table discovery with ACPI, SMBIOS, TPM logs, MOK variables, confidential-computing secrets, random seeds, framebuffer setup, EFI variables, capsule loader, sysfs/kobject exposure, architecture runtime-call code, and reboot/poweroff paths.

## Risks
ABI layout, packing, GUID byte order, and descriptor stride handling are critical because firmware may return descriptors larger than `sizeof(efi_memory_desc_t)`. Runtime calls can run under unusual page table and calling-convention constraints. Incorrect variable locking, nonblocking service use, or config-table trust can break boot, suspend, secure boot, or firmware updates.

## Test/Build Signals
Build coverage is strongly config-dependent. Useful signals include EFI boot on 32/64-bit firmware, runtime variable reads/writes, capsule loader tests, TPM/MOK table parsing, secure boot mode detection, memory attribute permission application, and !`CONFIG_EFI` builds using inline stubs.
