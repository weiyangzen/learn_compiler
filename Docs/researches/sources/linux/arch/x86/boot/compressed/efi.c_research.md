# Research: sources/linux/arch/x86/boot/compressed/efi.c

## Purpose
This file provides the decompressor’s early EFI discovery helpers. It determines EFI bitness, locates the EFI system table and configuration table, handles kexec-specific EFI setup data, and searches vendor tables by GUID.

## Important APIs/Data Structures
- Public functions: `efi_get_type()`, `efi_get_system_table()`, `efi_get_conf_table()`, and `efi_find_vendor_table()`.
- Internal helper: `get_kexec_setup_data()` and `get_vendor_table()`.
- Uses `struct boot_params`, `struct efi_info`, `struct setup_data`, and `struct efi_setup_data`.

## Control Flow
- `efi_get_type()` inspects the loader signature and rejects inaccessible above-4G system tables on non-64-bit builds.
- `efi_get_system_table()` reconstructs the physical address from low/high boot parameter halves.
- `efi_get_conf_table()` branches on EFI 32-bit versus 64-bit system table layout and optionally substitutes a kexec-provided config table.
- `efi_find_vendor_table()` iterates the configuration table and returns the entry whose GUID matches the requested one.

## Dependencies
- Depends on `misc.h` and `<asm/bootparam.h>`.
- Uses constants and types from `efi.h`.
- Some logic is conditional on `CONFIG_X86_64` because only 64-bit code handles the setup-data kexec EFI path.

## Integration Points
- `acpi.c` uses this file to find the ACPI RSDP in EFI configuration tables.
- `mem.c` uses it to find the unaccepted-memory table by GUID.
- The compressed boot path depends on this file whenever `CONFIG_EFI` is enabled.

## Risks
- Early EFI table access is extremely address-layout sensitive, especially for 32-bit-accessibility checks.
- The file treats some kexec EFI inconsistencies as “fall back to non-kexec EFI” rather than hard failure, which is pragmatic but subtle.
- GUID matching and table-length logic must stay aligned with the structure definitions in `efi.h`.

## Test/Build Signals
- Successful compilation under `CONFIG_EFI` is the build signal.
- Runtime signals include correct detection of EFI versus non-EFI boot, valid ACPI table lookup, and unaccepted-memory initialization in EFI environments.
