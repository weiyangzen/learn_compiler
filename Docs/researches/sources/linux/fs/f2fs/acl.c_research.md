# Research: sources/linux/fs/f2fs/acl.c

## Purpose

This file implements F2FS POSIX ACL support by converting ACLs between Linux VFS `struct posix_acl` objects and the F2FS on-disk xattr format, and by wiring ACL get/set/create operations to F2FS xattrs.

## Important APIs/Data Structures

- Conversion helpers: `f2fs_acl_size`, `f2fs_acl_count`, `f2fs_acl_from_disk`, and `f2fs_acl_to_disk`.
- VFS-facing APIs: `f2fs_get_acl`, `f2fs_set_acl`, and `f2fs_init_acl`.
- Internal setters: `__f2fs_get_acl`, `__f2fs_set_acl`, `f2fs_acl_update_mode`, `f2fs_acl_create`, `f2fs_acl_clone`, and `f2fs_acl_create_masq`.
- On-disk ACL structs are declared in `acl.h`: `f2fs_acl_header`, `f2fs_acl_entry_short`, and `f2fs_acl_entry`.

## Control Flow

`f2fs_get_acl` rejects RCU path lookup with `-ECHILD`, then reads either the access or default ACL xattr using `f2fs_getxattr`. If data exists, it is parsed by `f2fs_acl_from_disk`, which validates version, computes entry count from byte size, converts tags/permissions/ids, and rejects malformed trailing data.

`f2fs_set_acl` first rejects checkpoint-error filesystems with `-EIO`, then delegates to `__f2fs_set_acl`. Access ACLs may update inode mode via `f2fs_acl_update_mode`; equivalent ACLs are dropped and mode bits are adjusted. Default ACLs are only valid on directories. Non-null ACLs are serialized to disk and stored through `f2fs_setxattr`, then cached with `set_cached_acl`.

New inode ACL initialization starts in `f2fs_init_acl`. It derives default/access ACLs from the parent directory using `f2fs_acl_create`, marks the inode dirty, writes default ACL and access ACL xattrs if needed, and releases temporary ACL references.

## Dependencies

The file depends on F2FS xattr APIs, `posix_acl` helpers, idmapped mount/group capability checks, inode dirtying, checkpoint error state, and the F2FS allocator wrappers.

## Integration Points

- Used by inode operations through prototypes in `acl.h`.
- Stores ACLs under F2FS POSIX ACL xattr indexes with empty xattr names.
- Interacts with inode mode updates and cached ACL state in the VFS inode.
- Creation paths pass folios so ACL xattr updates can share inode/directory folio context.

## Risks

- The short-entry/full-entry serialized format is size-sensitive; malformed sizes or entry tags must be rejected precisely.
- Idmapped mount handling in mode updates affects S_ISGID preservation.
- ACL creation duplicates logic from generic POSIX ACL code, so divergence from upstream ACL semantics is a maintenance risk.
- Checkpoint error handling turns ACL set into `-EIO`, which callers must propagate correctly.

## Test/Build Signals

- Build with `CONFIG_F2FS_FS_POSIX_ACL=y`; verify stubs from `acl.h` when disabled.
- Runtime checks should cover access ACL get/set/remove, default ACL inheritance, equivalent ACL-to-mode folding, non-directory default ACL rejection, malformed xattr parsing, and checkpoint error behavior.
