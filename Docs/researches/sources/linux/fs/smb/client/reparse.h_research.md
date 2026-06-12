# Research: sources/linux/fs/smb/client/reparse.h

## Purpose
This header defines the local CIFS reparse-point interface shared between the reparse implementation and SMB version-specific code. It provides small conversion helpers, constants, inode matching logic, and prototypes for creating and parsing reparse-backed symlinks and special files.

## Important APIs/Data Structures
- `REPARSE_SYM_PATH_MAX` caps symbolic-link paths at 4060 characters.
- `IO_REPARSE_TAG_INTERNAL` is a CIFS-only sentinel used when reparse data cannot be fetched.
- `reparse_mkdev()` converts the WSL/NFS encoded 64-bit device value into a Linux `dev_t`.
- `wsl_make_kuid()` and `wsl_make_kgid()` honor mount uid/gid override flags before converting WSL EA values.
- `reparse_mode_nfs_type()` maps Linux `S_IF*` modes to NFS reparse inode types.
- `reparse_mode_wsl_tag()` maps Linux `S_IF*` modes to WSL/LX reparse tags.
- `reparse_inode_match()` decides whether a cached reparse inode still matches server metadata by tag and ctime.
- `cifs_open_data_reparse()` normalizes the reparse attribute bit in either POSIX or regular SMB2 open info.

## Control Flow
The inline helpers are used before and after full reparse-point parsing. Creation code calls the mode-to-tag helpers to select buffer formats. Lookup and revalidation paths can call `reparse_inode_match()` to decide whether cached inode state is still valid. Open-info handling calls `cifs_open_data_reparse()` to expose a consistent reparse-point decision regardless of whether the response carried POSIX file info or `smb2_file_all_info`.

## Dependencies
The header pulls in Linux inode, mode, and uid/gid types, CIFS global structures, mount context definitions, and common SMB FSCTL reparse tag definitions. It assumes `struct cifs_sb_info`, `struct cifs_fattr`, `struct cifs_open_info_data`, and related CIFS inode structures are already meaningful to callers.

## Integration Points
The exported prototypes are implemented by `reparse.c` and consumed by version-specific operation files such as `smb1ops.c` and SMB2/3 code. `smb2_get_reparse_point_buffer()` is declared here because higher-level reparse parsing needs a version-specific way to locate the returned buffer inside IOCTL responses.

## Risks
The inline functions encode policy, not only mechanical conversion. `reparse_inode_match()` intentionally ignores tag matching for `IO_REPARSE_TAG_INTERNAL`; misuse could hide stale reparse data. WSL uid/gid helpers depend on the current user namespace, so callers must understand the mount override behavior.

## Test/Build Signals
Compile coverage requires all users to agree on CIFS structure definitions and reparse tag constants. Behavioral tests should exercise mode-to-tag mappings, uid/gid override behavior, cached inode revalidation after ctime/tag changes, and `cifs_open_data_reparse()` for both POSIX and non-POSIX open-info formats.
