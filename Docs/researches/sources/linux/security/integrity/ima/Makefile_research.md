# Research: sources/linux/security/integrity/ima/Makefile

## Purpose
This Makefile builds IMA core and optional feature objects based on configuration.

## Important APIs/data structures
- `obj-$(CONFIG_IMA) += ima.o ima_iint.o` builds the main IMA composite and inode cache object.
- Core `ima-y` includes securityfs, queue, init, main hooks, crypto, API, policy, template, and template library objects.
- Optional objects include appraisal, modsig, kexec, blacklist keyring, asymmetric key measurement, early key queueing, and EFI boot policy.

## Control flow
Kbuild links mandatory IMA logic into `ima.o`, builds `ima_iint.o` separately, and adds feature files only when their Kconfig symbols are enabled. EFI secure/trusted boot policy is included only when both EFI and IMA boot policy are configured.

## Dependencies
The Makefile depends on `CONFIG_IMA`, `CONFIG_IMA_APPRAISE`, `CONFIG_IMA_APPRAISE_MODSIG`, `CONFIG_HAVE_IMA_KEXEC`, `CONFIG_IMA_BLACKLIST_KEYRING`, `CONFIG_IMA_MEASURE_ASYMMETRIC_KEYS`, `CONFIG_IMA_QUEUE_EARLY_BOOT_KEYS`, `CONFIG_EFI`, and `CONFIG_IMA_SECURE_AND_OR_TRUSTED_BOOT`.

## Integration points
It connects the listed IMA source files with unlisted policy/template/queue components that provide functions declared in `ima.h` and called by the files in this work item.

## Risks
Feature symbols must align with function stubs in `ima.h`; otherwise optional references can break linking. EFI policy is explicitly guarded by `ifeq ($(CONFIG_EFI),y)`.

## Test/build signals
Expected build output includes `ima.o` and `ima_iint.o` when IMA is enabled. Enabling appraisal/modsig/kexec/key features should add the corresponding object files without unresolved symbols.
