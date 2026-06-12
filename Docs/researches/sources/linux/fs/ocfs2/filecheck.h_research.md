# Research: sources/linux/fs/ocfs2/filecheck.h

## Purpose

`filecheck.h` defines the public data structures, limits, operation types, and lifecycle functions for OCFS2 online file checking. It is the shared contract between mount/superblock code and the sysfs implementation in `filecheck.c`.

## Important APIs/Data Structures

- Filecheck error codes range from success through failure, in-progress, read-only, journaled-buffer, invalid inode, block ECC, block number, valid-flag, generation, and unsupported errors.
- `OCFS2_FILECHECK_ERR_START` and `OCFS2_FILECHECK_ERR_END` bound mapped error codes.
- `struct ocfs2_filecheck` stores the entry list and queue counters.
- Queue limits are `OCFS2_FILECHECK_MINSIZE` and `OCFS2_FILECHECK_MAXSIZE`.
- Operation types are `OCFS2_FILECHECK_TYPE_CHK`, `OCFS2_FILECHECK_TYPE_FIX`, and `OCFS2_FILECHECK_TYPE_SET`.
- `struct ocfs2_filecheck_sysfs_entry` embeds the kobject, unregister completion, and filecheck state pointer.
- Lifecycle APIs are `ocfs2_filecheck_create_sysfs` and `ocfs2_filecheck_remove_sysfs`.

## Control Flow

This header has no executable logic. The enum values define how sysfs attribute names map to check, fix, and configuration operations. Mount code uses the create/remove declarations to manage per-superblock sysfs state.

## Dependencies

The header depends on Linux `types.h` and `list.h`, and on an externally visible `struct ocfs2_super` declaration from including contexts. It intentionally avoids implementation-specific sysfs helpers except for the kobject-containing structure required in `ocfs2_super`.

## Integration Points

`filecheck.c` implements the declared lifecycle functions and queue semantics. Superblock state embeds `struct ocfs2_filecheck_sysfs_entry`. Inode loading code interprets filecheck flags and returns errors mapped into this header's status range.

## Risks

The error-string array in `filecheck.c` must stay aligned with this enum. Changing min/max queue constants changes sysfs behavior. Because the sysfs entry structure embeds a kobject and completion, lifecycle ordering must preserve kobject release semantics.

## Test/Build Signals

Compilation validates that superblock and sysfs code agree on the structure layout and lifecycle declarations. Runtime signals include visible sysfs attributes, correct error strings for each enum value, and safe unmount after filecheck activity.
