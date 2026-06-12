# Research: sources/linux/include/linux/mnt_idmapping.h

## Purpose
`mnt_idmapping.h` defines VFS UID/GID wrapper types and helpers for translating credentials through mount and filesystem id mappings.

## Important APIs/Data Structures
Important data structures are opaque `struct mnt_idmap`, `vfsuid_t`, and `vfsgid_t`, plus exported `nop_mnt_idmap`, `invalid_mnt_idmap`, and `init_user_ns`. APIs include validity/equality helpers, conversions such as `make_vfsuid()`, `make_vfsgid()`, `from_vfsuid()`, `from_vfsgid()`, reference helpers `mnt_idmap_get()`/`mnt_idmap_put()`, group checks, mapping-presence checks, and `mapped_fsuid()`/`mapped_fsgid()` for inode creation.

## Control Flow
VFS callers convert kernel credentials into VFS IDs using the mount idmap and filesystem user namespace, check whether the mapped value is representable, then convert back when persisting into filesystem-owned objects. Fast inline helpers handle invalid sentinels and identity comparisons.

## Dependencies
It depends on Linux integer types and UID/GID namespace wrappers from `linux/uidgid.h`, and on current credential helpers used by the inline mapped fsuid/fsgid routines.

## Integration Points
Used by VFS create, ownership, permission, quota, and idmapped-mount paths. Filesystems call these helpers when translating between caller credentials, mount mappings, and filesystem storage namespaces.

## Risks
Confusing `kuid_t`/`kgid_t` with `vfsuid_t`/`vfsgid_t` can persist IDs in the wrong namespace. Invalid mappings must be rejected before ownership changes. The special `nop_mnt_idmap` and `invalid_mnt_idmap` sentinels are not ordinary refcounted idmaps.

## Test/Build Signals
Build with `CONFIG_MULTIUSER` enabled and disabled. Runtime signals include idmapped mount ownership tests, chown/create permission tests across user namespaces, and correct handling of unmapped IDs.
