# Research: sources/linux/security/apparmor/path.c

## Purpose
`path.c` converts kernel `struct path` objects into AppArmor mediation pathnames. It handles absolute versus chroot-relative resolution, disconnected mount paths, internal mounts, deleted dentries, sysctl paths under procfs, and directory trailing slash normalization.

## Important APIs/Data Structures
- `aa_path_name()` is the exported path-name lookup API used by AppArmor file, mount, and task auditing code.
- `d_namespace_path()` performs the actual namespace-aware path resolution and disconnected-path handling.
- `disconnect()` decides whether to strip a leading slash and return `-EACCES`, or force a connected prefix with `PATH_CONNECT_PATH`.
- `prepend()` is a local helper for safely adding prefixes into the reverse-filled path buffer.
- Path flags such as `PATH_CHROOT_REL`, `PATH_CONNECT_PATH`, `PATH_CHROOT_NSCONNECT`, `PATH_IS_DIR`, `PATH_MEDIATE_DELETED`, and `PATH_DELEGATE_DELETED` control behavior.

## Control Flow
`aa_path_name()` calls `d_namespace_path()` and maps common errors to audit-friendly info strings. `d_namespace_path()` first handles internal mounts using `dentry_path()` and a special `/proc/sys` correction. For normal mounts it either resolves relative to the current filesystem root with `__d_path()` or uses `d_absolute_path()`.

If resolution fails or the mount is not an AppArmor-owned namespace mount, the code falls back to `dentry_path_raw()` and marks the path disconnected. Deleted positive dentries become `-ENOENT` unless profile flags request deleted-entry mediation. Successful directory lookups append a trailing slash except for root.

## Dependencies
- Kernel VFS path helpers, mount flags, `current->fs`, procfs magic values, and dentry state helpers.
- AppArmor global path buffer sizing through `aa_g_path_max`.
- AppArmor namespace mount predicate `our_mnt()` and profile path flags.

## Integration Points
- Mount mediation, file mediation, executable path audit, and other AppArmor components depend on this single pathname policy representation.
- Error info strings are surfaced in AppArmor audit logs and influence policy diagnostics.
- Chroot and namespace behavior is shared with profile visibility and path attachment semantics.

## Risks
- Pathname construction is security-critical: disconnected path handling must not accidentally produce a trusted absolute name.
- Buffer arithmetic relies on `aa_g_path_max` and reverse path filling.
- Deleted dentries may be either real deleted files or transient filesystem states; the flags decide whether mediation can proceed.
- The procfs `/sys` special case is hard-coded and marked for future namespace-aware cleanup.

## Test/Build Signals
- Build coverage comes with AppArmor path mediation.
- Runtime audit strings such as "deleted entry", "disconnected path", and "name too long" indicate key paths.
- Tests should cover chroot-relative lookup, disconnected mounts, internal procfs paths, deleted dentries, directory slash appending, and `PATH_CONNECT_PATH` behavior.
