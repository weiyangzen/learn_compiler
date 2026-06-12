# Research: sources/linux/security/apparmor/file.c

## Purpose

`file.c` implements AppArmor file permission mediation, path matching, hard-link checks, open-file revalidation, inherited file cleanup, and file-specific audit formatting.

## Important APIs and Data Structures

- Public APIs include `aa_audit_file()`, `aa_lookup_condperms()`, `aa_str_perms()`, `__aa_path_perm()`, `aa_path_perm()`, `aa_path_link()`, `aa_file_perm()`, and `aa_inherit_files()`.
- `struct path_cond` carries object uid and mode for owner-conditional policy.
- `struct aa_perms default_perms` is returned when a ruleset has no permission table.
- File-context caching uses `struct aa_file_ctx`, `update_file_ctx()`, `fctx->label`, and `fctx->allow`.
- Unix socket file revalidation bridges to `aa_unix_file_perm()` through `__file_sock_perm()`.

## Control Flow

Path checks allocate a temporary path buffer, resolve a pathname with profile path flags, match the profile file DFA with `aa_str_perms()`, apply owner-condition permissions, and audit through `aa_audit_file()`. Hard-link checks first validate link permissions, then validate the paired target from the DFA null transition and optionally enforce the subset rule.

`aa_file_perm()` first checks the cached file context under RCU. If the current label is already covered and requested permissions are cached, it returns quickly; otherwise it obtains the newest file label and revalidates either as a mediated path or socket file. On successful revalidation it merges the subject label into the file context and extends cached permissions. `aa_inherit_files()` revalidates files across inherited descriptor tables and replaces unauthorized descriptors with AppArmor's `.null` device.

## Dependencies

The file depends on VFS file/path/dentry/inode APIs, mount idmapping for owner uid, TTY and fdtable iteration, AppArmor path, match, policy, audit, label, credential, network, and AF_UNIX helpers.

## Integration Points

It is used by AppArmor LSM file/path hooks and by domain transition code for audit reporting. AF_UNIX mediation calls into `aa_path_perm()` for pathname sockets, while `aa_file_perm()` calls back into AF_UNIX for socket-file revalidation. The `.null` path is created by `apparmorfs.c`.

## Risks

Path resolution errors must be audited without dereferencing invalid names. Cached file permissions are not full revocation, so stale-profile behavior must remain conservative. Owner-conditional permissions depend on correct idmapped uid conversion. Hard-link subset checks must preserve exec transition safety. Inherited file replacement must avoid leaking unauthorized descriptors while handling allocation/open failures.

## Test and Build Signals

Signals include correct allow/deny/audit masks for read/write/exec/link/mmap/lock operations, owner-conditional policy behavior, hard-link target/subset enforcement, revalidation after profile change, unauthorized inherited fd replacement with `.null`, and Unix socket file checks. Lockdep/RCU checks are valuable for file-context cache paths.
