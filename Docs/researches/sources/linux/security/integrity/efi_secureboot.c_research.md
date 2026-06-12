# Research: sources/linux/security/integrity/efi_secureboot.c

## Purpose
This file provides a cached `arch_get_secureboot()` helper for integrity code to query whether EFI secure boot is enabled.

## Important APIs/data structures
- `arch_get_secureboot()` returns a boolean secure-boot state.
- `get_sb_mode()` queries EFI runtime variables through `efi_get_secureboot_mode()`.
- `arch_efi_boot_mode` may be supplied by an architecture, otherwise defaults to unset.

## Control flow
On first call, if EFI boot is enabled, `arch_get_secureboot()` uses an architecture-provided boot mode if set; otherwise it calls `get_sb_mode()`. The result is cached in static variables, and subsequent calls return whether the cached mode is enabled.

## Dependencies
The file depends on EFI runtime service availability, `efi.get_variable`, architecture EFI hooks, and `linux/secure_boot.h` mode definitions.

## Integration points
IMA and EVM boot-parameter parsing use `arch_get_secureboot()` to ignore weakening modes such as `ima_appraise=off/log/fix` or `evm=fix` when secure boot is active. IMA EFI policy generation also uses this helper.

## Risks
The comment warns not to call this too early because EFI variable access can hang before runtime services are safe. Systems without EFI variable support return unknown/false, which can affect policy hardening.

## Test/build signals
Build inclusion is controlled by `CONFIG_EFI`. Runtime signals are informational log lines indicating secure boot enabled, disabled, unknown, or no EFI variable support.
