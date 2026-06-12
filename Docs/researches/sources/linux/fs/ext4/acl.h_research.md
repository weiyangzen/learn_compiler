# Research: sources/linux/fs/ext4/acl.h

## Purpose
This header defines ext4's on-disk POSIX ACL xattr format and exposes ACL helper prototypes or disabled-feature fallbacks. It provides the size/count calculations used by ACL serialization and validation.

## Important APIs and Data Structures
- `EXT4_ACL_VERSION` identifies the on-disk ACL format.
- `ext4_acl_entry`, `ext4_acl_entry_short`, and `ext4_acl_header` define serialized ACL records.
- `ext4_acl_size()` computes the serialized byte length for a given ACL entry count.
- `ext4_acl_count()` validates a serialized size and returns how many ACL entries it contains.
- Under `CONFIG_EXT4_FS_POSIX_ACL`, the header declares `ext4_get_acl()`, `ext4_set_acl()`, and `ext4_init_acl()`; otherwise it maps get/set to `NULL` and makes init a no-op.

## Control Flow
Callers use the inline size/count helpers before allocating or decoding ACL buffers. Conditional compilation determines whether inode operations can install real ACL callbacks or disabled fallbacks.

## Dependencies
The header depends on `<linux/posix_acl_xattr.h>` and on ext4 journaling type `handle_t` being available to users of `ext4_init_acl()`.

## Integration Points
`acl.c` implements the declared functions. Inode creation paths call `ext4_init_acl()`, while inode operation tables can expose `ext4_get_acl` and `ext4_set_acl` when ACL support is enabled.

## Risks
The first four ACL entries use a shorter disk record than named user/group entries, so size/count calculations must remain aligned with `acl.c` serialization. Disabled-feature macros must remain type-compatible with inode operation assignments.

## Test and Build Signals
Build with ACL support enabled and disabled to exercise both branches. Unit or runtime validation should feed legal and illegal ACL blob sizes into the count logic through `getfacl`/`setfacl` or lower-level xattr tests.
