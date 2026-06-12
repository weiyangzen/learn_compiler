# Research: sources/linux/fs/ocfs2/ocfs2_lockid.h

## Purpose
`ocfs2_lockid.h` defines OCFS2 distributed lock ID naming limits, lock type enumeration values, and helpers that map lock types to compact characters and human-readable strings. These identifiers are used by OCFS2 DLM integration to name metadata, data, superblock, dentry, quota, recovery, refcount, and trim locks consistently across nodes.

## Important APIs/Data Structures
- `OCFS2_LOCK_ID_MAX_LEN` is 32, matching the documented lock name layout: type character, six pad characters, 16 hex characters for block number, 8 hex characters for generation, and NUL terminator.
- `OCFS2_LOCK_ID_PAD` defines the reserved six-character pad.
- `OCFS2_DENTRY_LOCK_INO_START` marks the inode substring start used by dentry lock naming.
- `enum ocfs2_lock_type` enumerates lock classes: meta, data, super, rename, RW, dentry, open, flock, quota info, NFS sync, orphan scan, refcount, trim FS, and count sentinel.
- `ocfs2_lock_type_char()` maps lock types to single-character lock-name prefixes.
- `ocfs2_lock_type_strings[]` and `ocfs2_lock_type_string()` provide debug/display names.

## Control Flow
`ocfs2_lock_type_char()` is a switch that returns a stable one-character code for each known lock type and `'\0'` for invalid input. `ocfs2_lock_type_string()` indexes the string table, with a kernel-only `BUG_ON()` for out-of-range types.

## Dependencies
The header is mostly self-contained. Under `__KERNEL__`, `ocfs2_lock_type_string()` assumes `BUG_ON()` is available from kernel headers included by its consumers.

## Integration Points
- Included by `ocfs2.h`, where `struct ocfs2_lock_res` stores `l_name` and `l_type`.
- DLM glue constructs lock names using the character mapping and debug code uses the string mapping.
- Name layout must align with lock resource creation and diagnostic output across OCFS2 nodes.

## Risks
- Lock type character changes are cluster protocol changes in practice; mismatched nodes would refer to different resources.
- Adding enum values requires updating both the character switch and string table.
- `ocfs2_lock_type_string()` indexes directly after a kernel-only assertion; non-kernel users must avoid invalid enum values.

## Test/Build Signals
- Build signals include all lock users compiling with the enum and helper definitions.
- Runtime signals include successful cluster locking for each lock type, readable debugfs/trace lock names, and no invalid type assertions during mount, recovery, quota, refcount, or trim operations.
