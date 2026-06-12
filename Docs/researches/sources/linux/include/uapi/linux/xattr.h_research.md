# Research: sources/linux/include/uapi/linux/xattr.h

## Purpose
Defines extended attribute flags, syscall argument layout, namespace prefixes, and well-known security/system xattr names.

## Important APIs/data structures
Exports `XATTR_CREATE`, `XATTR_REPLACE`, `struct xattr_args`, namespace prefix strings and lengths, security labels such as EVM/IMA/SELinux/Smack/AppArmor/capability/BPF LSM, and POSIX ACL xattr names.

## Control flow
User space passes create/replace flags to xattr syscalls and uses namespace/name constants to set, get, list, or remove attributes. The `xattr_args` structure supports newer extensible syscall plumbing.

## Dependencies
Includes `linux/libc-compat.h` and `linux/types.h`.

## Integration points
Used by filesystems, security modules, backup tools, container runtimes, ACL utilities, and libc/syscall wrappers.

## Risks
Prefix constants are policy-sensitive; incorrect names can bypass or fail security metadata handling. `XATTR_CREATE` and `XATTR_REPLACE` have opposite existence constraints.

## Test/build signals
Signals include setxattr/getxattr/listxattr/removexattr tests across namespaces, ACL preservation, file capability handling, and security label round trips.
