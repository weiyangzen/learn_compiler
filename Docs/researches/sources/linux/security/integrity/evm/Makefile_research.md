# Research: sources/linux/security/integrity/evm/Makefile

## Purpose
This Makefile builds the EVM composite object and conditionally includes POSIX ACL support.

## Important APIs/data structures
- `obj-$(CONFIG_EVM) += evm.o` builds EVM when configured.
- `evm-y := evm_main.o evm_crypto.o evm_secfs.o` defines mandatory EVM components.
- `evm-$(CONFIG_FS_POSIX_ACL) += evm_posix_acl.o` adds ACL xattr detection support.

## Control flow
Kbuild links mandatory EVM enforcement, crypto, and securityfs files into `evm.o`; POSIX ACL handling is included only when filesystem ACL support exists.

## Dependencies
The Makefile depends on `CONFIG_EVM` and `CONFIG_FS_POSIX_ACL` from Kconfig.

## Integration points
The resulting `evm.o` provides LSM hooks, securityfs controls, HMAC/signature calculation, and optional ACL helper integration.

## Risks
Without `CONFIG_FS_POSIX_ACL`, ACL helper behavior falls back to inline stubs in EVM code. Build order is inherited from the parent integrity Makefile and affects LSM ordering relative to IMA.

## Test/build signals
Expected build output is `evm.o` with the three mandatory objects and optionally `evm_posix_acl.o`. Missing symbols around `posix_xattr_acl()` indicate ACL config/object mismatch.
