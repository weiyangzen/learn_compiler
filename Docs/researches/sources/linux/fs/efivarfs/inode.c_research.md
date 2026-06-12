# Research: sources/linux/fs/efivarfs/inode.c

## Purpose
This file implements efivarfs inode creation, directory operations, unlink handling, immutable flag exposure, and attribute-setting behavior for EFI variable dentries.

## Important APIs/Data Structures
The key exported helper is `efivarfs_get_inode`. Directory operations are `efivarfs_dir_inode_operations`, with `.lookup`, `.unlink`, and `.create`. Regular file inode operations support `.fileattr_get`, `.fileattr_set`, and `.setattr`. Important data includes `struct efivar_entry`, `struct efivarfs_fs_info`, mount uid/gid options, EFI GUIDs, and immutable inode flags.

## Control Flow
`efivarfs_get_inode` allocates a VFS inode, applies mount uid/gid, assigns mode, timestamps, and immutable state based on removability, then chooses file or directory operations. Create validates names of the form `VariableName-GUID`, parses the GUID, blocks the Linux random seed table GUID, checks whether the variable should be removable, allocates an inode, populates the EFI variable name and vendor GUID, stores the entry in `i_private`, and makes the dentry persistent. Unlink deletes the firmware variable first and only then calls `simple_unlink`.

## Dependencies
The file depends on EFI GUID parsing, UUID validation, file attribute APIs, VFS simple directory helpers, and validation/removability rules from `vars.c`.

## Integration Points
`super.c` calls `efivarfs_get_inode` to create the root and initial variable files. `file.c` expects `inode->i_private` to reference the embedded `efivar_entry`. File attributes expose or update the VFS immutable flag used to protect non-removable firmware variables.

## Risks
Name validation is critical because filenames encode firmware variable identity. Incorrect removability policy could make sensitive boot variables mutable or hide legitimate delete operations. The custom setattr intentionally avoids size updates so users cannot fake firmware variable size with truncate-like metadata operations.

## Test/Build Signals
Tests should cover valid and invalid variable filenames, GUID parsing case behavior, blocked random seed variable creation, immutable flag get/set, unlink deleting firmware state, and create/open/write/release lifecycles.
