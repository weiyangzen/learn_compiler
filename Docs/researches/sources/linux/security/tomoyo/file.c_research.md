# Research: sources/linux/security/tomoyo/file.c

## Purpose
`file.c` implements TOMOYO policy parsing, matching, auditing, and permission checks for file-related operations except the mount runtime normalization path. It covers single-path operations, open read/write/append, path-plus-number operations, mkdev, two-path operations, execute permission, and parsing of `file mount` ACL entries.

## Important APIs and Data Structures
- Operation-to-MAC maps: `tomoyo_p2mac`, `tomoyo_pnnn2mac`, `tomoyo_pp2mac`, and `tomoyo_pn2mac` translate file operation indexes to profile MAC indexes.
- Union helpers: `tomoyo_put_name_union()`, `tomoyo_compare_name_union()`, `tomoyo_put_number_union()`, and `tomoyo_compare_number_union()`.
- Runtime checks: `tomoyo_execute_permission()`, `tomoyo_check_open_permission()`, `tomoyo_path_perm()`, `tomoyo_path_number_perm()`, `tomoyo_mkdev_perm()`, and `tomoyo_path2_perm()`.
- Policy update helpers create and merge `struct tomoyo_path_acl`, `tomoyo_path_number_acl`, `tomoyo_mkdev_acl`, `tomoyo_path2_acl`, and `tomoyo_mount_acl`.
- Matchers include `tomoyo_check_path_acl()`, `tomoyo_check_path_number_acl()`, `tomoyo_check_path2_acl()`, `tomoyo_check_mkdev_acl()`, and mount duplicate checking.
- `tomoyo_write_file()` parses `file ` domain-policy entries and dispatches to the right update helper.

## Control Flow
- Runtime permission functions initialize request info, acquire `tomoyo_read_lock()`, resolve real paths using `tomoyo_realpath_from_path()`, fill operation-specific request parameters, run `tomoyo_check_acl()` with the relevant matcher, then call an audit function that routes to `tomoyo_supervisor()`.
- `tomoyo_execute_permission()` always checks ACLs even when execute MAC mode is disabled so domain transition preferences attached to execute ACLs can still be observed.
- Directory operations normalize paths with trailing `/` when TOMOYO policy syntax expects directory names (`mkdir`, `rmdir`, `chroot`, directory rename/link, pivot_root).
- Symlink creation encodes the symlink target into `obj.symlink_target` so conditions can inspect `symlink.target`.
- Policy writes parse permission names, support slash-combined permission strings through `tomoyo_permstr()`, and merge permissions into existing ACL entries by setting or clearing bits.
- `file mount` policy lines are parsed here into `struct tomoyo_mount_acl`; actual mount request normalization and checking occurs in `mount.c`.

## Dependencies
- Depends on `common.h` for request structs, ACL structs, parsing helpers, condition/domain update helpers, path matching, profile modes, and audit/supervisor integration.
- Uses realpath helpers, string encoding, numeric parsing, group matching, device number decoding, VFS path/dentry state, and slab allocation.
- Integrated with `domain.c` for execute transition behavior and with `condition.c` through populated `struct tomoyo_obj_info`.

## Integration Points
- LSM hook code outside the listed files should call this file's exported permission APIs for open, execute, path, path-number, mkdev, and path2 operations.
- `common.c` calls `tomoyo_write_file()` when parsing domain or ACL-group policy lines beginning with `file `.
- `mount.c` uses the `TOMOYO_TYPE_MOUNT_ACL` policy format parsed here.
- `gc.c` must free every name/number union embedded in each file ACL type.

## Risks
- Correct path normalization is operation-specific. Missing trailing slash normalization can make directory policy appear ineffective.
- Permission bit merging uses `READ_ONCE()`/`WRITE_ONCE()` on shared ACL entries. Changes must preserve concurrent read safety under SRCU.
- Execute checks have special behavior for transition preferences; treating them like ordinary disabled checks would break domain transitions.
- Mount ACL duplicate detection lives here while runtime checking lives in `mount.c`; the parser and checker must keep field order and semantics aligned.
- `tomoyo_get_realpath()` allocations must be freed on all paths to avoid leaks during frequent filesystem hooks.

## Test and Build Signals
- Runtime tests should cover read/write/append open, unlink/getattr/rmdir/truncate/symlink/chroot/umount, create/mkdir/mkfifo/mksock/ioctl/chmod/chown/chgrp, mkblock/mkchar, rename/link/pivot_root, and execute.
- Policy tests should verify permission merging, deletion of individual bits, group-based name/number matches, conditions, and mount ACL parsing.
- Build/static signals include array size consistency with enum limits and no missing exported tables used by `common.c`.
