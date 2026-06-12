# Research: sources/linux/security/integrity/ima/ima_efi.c

## Purpose
This file provides architecture secure-boot IMA policy rules for EFI secure boot systems.

## Important APIs/data structures
- `sb_arch_rules[]` is a NULL-terminated set of policy rule strings for kexec, modules, policy signing, and measurement.
- `arch_get_ima_policy()` returns those rules when architecture policy is enabled and secure boot is active.

## Control flow
If `CONFIG_IMA_ARCH_POLICY` is enabled and `arch_get_secureboot()` returns true, the function enforces module and kexec signature modes, then returns the secure-boot rule array. Otherwise it returns `NULL`.

## Dependencies
The file depends on secure boot detection, module signature enforcement, kexec signature enforcement, and IMA architecture policy configuration.

## Integration points
IMA policy initialization can call `arch_get_ima_policy()` to add runtime secure-boot-specific rules. The rules interact with IMA appraisal and measurement hooks for `KEXEC_KERNEL_CHECK`, `MODULE_CHECK`, and optional `POLICY_CHECK`.

## Risks
Rules are conditional on compile-time signature configs; if kernel/module signature enforcement is not built in, IMA appraisal rules compensate. Returning `NULL` when secure boot is inactive avoids these restrictions.

## Test/build signals
Build inclusion requires EFI plus `CONFIG_IMA_SECURE_AND_OR_TRUSTED_BOOT`. Runtime tests should verify secure boot enables module/kexec signature enforcement and installs the expected policy rules.
