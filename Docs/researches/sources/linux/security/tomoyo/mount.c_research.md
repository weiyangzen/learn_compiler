# Research: sources/linux/security/tomoyo/mount.c

## Purpose
`mount.c` implements runtime permission checks for TOMOYO `file mount` policy. It normalizes Linux mount flags and device/type/path inputs into TOMOYO's `dev dir type flags` ACL tuple, resolves real paths where required, and delegates policy matching/audit to the shared domain ACL machinery.

## Important APIs and Data Structures
- `tomoyo_mounts[]` maps special mount operations to TOMOYO policy tokens such as `--bind`, `--move`, `--remount`, and propagation operations.
- `tomoyo_mount_permission()` is the exported permission check called by mount hooks.
- `tomoyo_mount_acl()` builds `struct tomoyo_request_info` mount parameters from raw mount arguments.
- `tomoyo_check_mount_acl()` compares request flags, filesystem type, directory, and optionally device against `struct tomoyo_mount_acl`.
- `tomoyo_audit_mount_log()` formats audit/supervisor lines as `file mount <dev> <dir> <type> 0x<flags>`.

## Control Flow
- `tomoyo_mount_permission()` initializes request info for `TOMOYO_MAC_FILE_MOUNT`, strips legacy magic flags, converts remount/bind/move/propagation flags into special type tokens, rejects conflicting propagation flags, defaults missing type to `<NULL>`, then calls `tomoyo_mount_acl()` under `tomoyo_read_lock()`.
- `tomoyo_mount_acl()` encodes the filesystem type, resolves the mount point realpath, determines whether a device is required or should be ignored based on special type or filesystem flags, resolves or encodes the device name, fills `r->param.mount`, runs `tomoyo_check_acl()`, and audits/supervises.
- For bind/move mounts, `dev_name` must resolve as a path and `need_dev` is negative to indicate a directory source. For block-device filesystems, `need_dev` is positive. For pseudo filesystems or ignored-device operations, device is encoded as text or `<NULL>`.
- Cleanup releases encoded strings, filesystem type references, and any path reference obtained by `kern_path()`.

## Dependencies
- Depends on `common.h` for request structures, mount ACL structure, profile/request initialization, ACL checks, name/number union matching, encoding, and realpath helpers.
- Uses Linux mount flag constants, filesystem type lookup, path lookup, path reference release, and slab allocation.
- Policy parsing for `file mount` entries is implemented in `file.c`; this file consumes that ACL shape at runtime.

## Integration Points
- LSM mount hooks outside this subset call `tomoyo_mount_permission()`.
- `common.c` prints mount ACLs and dispatches policy writes through `tomoyo_write_file()`.
- `condition.c` can inspect `obj.path1` and `obj.path2` attributes populated for device/source and mount-point paths.
- `gc.c` releases mount ACL name and number unions.

## Risks
- Mount flag normalization directly changes policy keys. Missing a flag clear or special-case conversion can make policy impossible to match.
- Device handling is type-dependent: ignored devices, encoded text devices, directory sources, and block devices have different lookup and matching behavior.
- `get_fs_type()` failure returns `-ENODEV`; tests must distinguish unknown filesystems from denied TOMOYO policy.
- Conflicting propagation flags return `-EINVAL` before policy checks, preserving VFS-like semantics.

## Test and Build Signals
- Runtime tests should cover ordinary device-backed mounts, pseudo filesystems with no device, bind, move, remount, shared/private/slave/unbindable propagation, missing device, and unknown filesystem type.
- Policy tests should verify `file mount` ACL parsing in `file.c` matches the tuple emitted by `tomoyo_audit_mount_log()`.
- Build signals include availability of mount flag constants and filesystem lookup APIs for the target kernel configuration.
