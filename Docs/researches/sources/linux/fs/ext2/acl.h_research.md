# Research: sources/linux/fs/ext2/acl.h

## Purpose
This header defines the ext2 on-disk POSIX ACL payload format, helper functions for sizing/counting ACL entries, and conditional declarations or stubs for ACL integration.

## Important APIs/Data Structures
- `EXT2_ACL_VERSION` identifies the supported ext2 ACL xattr format.
- `ext2_acl_entry` stores ACL tag, permissions, and UID/GID id for named user/group entries.
- `ext2_acl_entry_short` stores ACL tag and permissions for entries without an id.
- `ext2_acl_header` stores the little-endian version field at the front of the xattr value.
- `ext2_acl_size()` computes serialized size from entry count.
- `ext2_acl_count()` computes entry count from serialized size and returns `-1` for invalid layouts.

## Control Flow
The inline helpers encode the ext2 ACL layout rule: the first four entries can use the short format, while entries beyond that use the full format with an id. The bottom of the header either declares `ext2_get_acl()`, `ext2_set_acl()`, and `ext2_init_acl()` when ACL support is compiled, or supplies no-op/null hooks when it is not.

## Dependencies
The header depends on `linux/posix_acl_xattr.h` for ACL constants and generic POSIX ACL types. Conditional declarations depend on `CONFIG_EXT2_FS_POSIX_ACL`.

## Integration Points
`acl.c` uses the format definitions and helpers for conversion. `ialloc.c`, `file.c`, and `namei.c` include this header to call initialization and install inode operation hooks that compile cleanly whether ACL support is enabled or disabled.

## Risks
- `ext2_acl_count()` is a format gate for untrusted xattr data; incorrect arithmetic could accept truncated or overlong ACL payloads.
- The conditional stubs must match the real function signatures closely enough to keep callers and operation tables correct under both configurations.
- The layout assumes ext2's historical short/full entry split; changing it would break on-disk compatibility.

## Test/Build Signals
- With `CONFIG_EXT2_FS_POSIX_ACL=y`, callers should link against `acl.c`.
- With ACL support disabled, operation hooks become `NULL` and `ext2_init_acl()` returns success without writing ACL xattrs.
- Unit-style validation can exercise `ext2_acl_size()`/`ext2_acl_count()` round trips for counts below, equal to, and above four entries, plus invalid byte sizes.
