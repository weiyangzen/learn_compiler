# Research: sources/linux/security/integrity/evm/evm_posix_acl.c

## Purpose
This small file identifies POSIX ACL xattr names for EVM's special ACL handling paths.

## Important APIs/data structures
- `posix_xattr_acl()` returns true for `system.posix_acl_access` or `system.posix_acl_default`.

## Control flow
The function compares the requested xattr string length and content against the two POSIX ACL xattr constants and returns 1 on match, 0 otherwise.

## Dependencies
It depends on Linux xattr constants and the external EVM declaration in `linux/evm.h`.

## Integration points
`evm_main.c` uses this helper to treat ACL xattrs as metadata-affecting operations even though they are not under the `security.*` namespace.

## Risks
The function performs exact comparisons; any new ACL xattr naming convention would need explicit support. It is compiled only when `CONFIG_FS_POSIX_ACL` is set.

## Test/build signals
Build inclusion is controlled by `CONFIG_FS_POSIX_ACL`. Behavior can be tested by setting/removing access and default ACLs and verifying EVM pre/post ACL hooks run.
