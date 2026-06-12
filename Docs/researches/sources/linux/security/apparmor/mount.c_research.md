# Research: sources/linux/security/apparmor/mount.c

## Purpose
`mount.c` implements AppArmor mediation for mount-family operations: new mounts, remounts, bind mounts, propagation changes, move mounts, unmounts, and pivot_root. It converts VFS paths and mount parameters into policy DFA matches, applies profile modes, and emits AppArmor audit records for allowed, denied, quiet, and forced-audit decisions.

## Important APIs/Data Structures
- `aa_remount()`, `aa_bind_mount()`, `aa_mount_change_type()`, `aa_move_mount()`, `aa_move_mount_old()`, `aa_new_mount()`, `aa_umount()`, and `aa_pivotroot()` are the exported mediation entry points used by AppArmor LSM hooks.
- `audit_mount()` and `audit_cb()` fill mount-specific audit fields such as `fstype`, `srcname`, `trans`, mount flags, and filesystem data.
- `do_match_mnt()` is the core DFA matcher for mount point, source device/name, filesystem type, ordered mount flags, and optional data.
- `match_mnt_path_str()` and `match_mnt()` bridge kernel `struct path` objects to pathname strings via `aa_path_name()`.
- `build_pivotroot()` computes the label transition for pivot_root and returns either the replacement label or an error pointer.

## Control Flow
Most entry points allocate one or two AppArmor path buffers, normalize the operation flags, and iterate confined profiles with `fn_for_each_confined()`. The profile callback first checks whether the ruleset mediates `AA_CLASS_MOUNT`, resolves the mount point and optional source path, then calls `do_match_mnt()`.

`do_match_mnt()` walks the mount DFA in fixed order: mount point, null separator, device/source name, null separator, filesystem type, null separator, ordered flag bytes, and optionally mount data if the permission result requests continued matching. The resulting `aa_perms` is audited and checked for the requested operation bit.

`aa_new_mount()` additionally looks up the filesystem type to detect binary mount data and whether a real device path is required. `aa_umount()` matches the mount root path against `AA_MAY_UMOUNT`. `aa_pivotroot()` builds a target label across all profiles and replaces the current task label if the operation succeeds.

## Dependencies
- AppArmor policy, label, domain, file, path, audit, and DFA helpers.
- Kernel VFS path helpers including `kern_path()`, `path_put()`, `get_fs_type()`, filesystem flags, and mount flag definitions.
- Profile rulesets with `AA_CLASS_MOUNT` starts and permission tables.

## Integration Points
- Called from AppArmor LSM mount hooks for classic and newer mount APIs.
- Uses `aa_path_name()` from `path.c`, so path namespace and deleted/disconnected path behavior directly affects decisions.
- Uses `aa_replace_current_label()` from task code for pivot_root label changes.
- Audit output is consumed by the AppArmor audit infrastructure and userspace policy debugging tools.

## Risks
- DFA component order is part of the policy ABI; changing it would invalidate compiled policies.
- Binary mount data is intentionally not string-matched, so filesystem type detection must be correct.
- Buffer allocation and paired `aa_put_buffer()` calls appear on many error paths.
- Disconnected paths, detached move mounts, and pivot_root transitions are security-sensitive because source path visibility may be partial.
- Mount flag filtering must match the VFS operation semantics to avoid policy bypass or false denial.

## Test/Build Signals
- Build coverage requires AppArmor mount mediation and the AppArmor LSM object files.
- Runtime signals are AppArmor audit records for `OP_MOUNT`, `OP_UMOUNT`, and `OP_PIVOTROOT`, including failure info from `mnt_info_table`.
- Useful tests cover remount data, bind source path lookup, filesystem types with `FS_REQUIRES_DEV`, propagation flags, detached move mounts, and pivot_root success/failure.
