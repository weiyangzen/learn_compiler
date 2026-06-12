# Research: sources/linux/security/keys/encrypted-keys/Makefile
## Purpose
This Makefile builds the encrypted keys key type and optional trusted-key masterkey support.

## Important APIs/Data Structures
- `obj-$(CONFIG_ENCRYPTED_KEYS)` builds `encrypted-keys.o`.
- `encrypted-keys-y` includes `encrypted.o` and `ecryptfs_format.o`.
- `masterkey-*` variables add `masterkey_trusted.o` when trusted keys and encrypted keys are enabled in compatible built-in/module combinations.

## Control Flow
The kernel build system composes `encrypted-keys.o` from the listed objects according to configuration.

## Dependencies
It depends on `CONFIG_ENCRYPTED_KEYS` and `CONFIG_TRUSTED_KEYS` from keys Kconfig.

## Integration Points
`ecryptfs_format.c` in this work item is linked into encrypted keys through this Makefile.

## Risks
The masterkey conditional variables must match built-in/module combinations or trusted masterkey support may be omitted.

## Test/Build Signals
Signals include successful encrypted-keys builds as built-in and module, with and without trusted keys, and presence of eCryptfs format helpers in the linked object.
