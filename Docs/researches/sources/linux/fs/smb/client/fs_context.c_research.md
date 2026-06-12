# Research: sources/linux/fs/smb/client/fs_context.c

## Purpose

`fs_context.c` implements CIFS/SMB3 mount-context parsing, validation, default initialization, remount/reconfigure policy, and conversion from parsed options into superblock mount flags. It is the new mount API front end for SMB client mounts and owns how user-provided mount parameters become `struct smb3_fs_context`.

## Important APIs/data structures

- `const struct fs_parameter_spec smb3_fs_parameters[]` declares supported mount parameters, aliases, value types, and ignored compatibility options.
- `struct smb3_fs_context` is the central parsed mount configuration object allocated by `smb3_init_fs_context()`.
- Match tables map string values for SMB dialects, security flavors, cache modes, reparse modes, symlink modes, and upcall targets.
- `smb3_fs_context_ops` installs `.parse_param`, `.parse_monolithic`, `.get_tree`, `.reconfigure`, and `.free` callbacks on the VFS `fs_context`.
- `smb3_parse_devname()`, `cifs_sanitize_prepath()`, and `smb3_fs_context_fullpath()` parse and normalize UNC source paths.
- `smb3_update_mnt_flags()` translates context booleans into `CIFS_MOUNT_*` bits on `struct cifs_sb_info`.
- `smb3_fs_context_dup()`, `smb3_cleanup_fs_context_contents()`, and `smb3_cleanup_fs_context()` manage dynamic string ownership.

## Control flow

Initialization starts in `smb3_init_fs_context()`, which allocates `struct smb3_fs_context`, sets workstation/RFC1001 defaults from `utsname()`, installs uid/gid defaults, initializes cache, timeout, dialect, multichannel, reparse, symlink, and Unicode defaults, then attaches the context and operations to `fc`.

Parameter parsing happens either one option at a time through `smb3_fs_context_parse_param()` or through `smb3_fs_context_parse_monolithic()`, which splits legacy comma-separated data and passes each key/value to `vfs_parse_fs_string()`. The parser handles empty username/password values specially, calls `fs_parse()` for typed conversion, then switches on option IDs to update the context. It validates ranges for I/O sizes, attribute cache times, echo interval, max credits, max channels, cached directory count, and handle timeout. String options transfer ownership from `param->string` using `no_free_ptr()` where appropriate.

Mount creation calls `smb3_get_tree()`, which validates the context, serializes mounting with `cifs_mount_mutex`, and delegates to `cifs_smb3_do_mount()`. Validation enforces dialect constraints such as RDMA requiring SMB3, requires a usable UNC, derives `ip=` from the UNC if needed, sets the port, and resolves implicit `forceuid`/`forcegid` behavior.

Reconfigure calls `smb3_reconfigure()`. It first rejects incompatible changes such as UNC, username, domain, security type, multiuser, posix paths, nodename, iocharset, Unicode, and RFC1001 session-init changes. It duplicates old state for rollback, preserves immutable strings from the active context, optionally accepts new passwords only when reconnect is needed, aligns inherited/new I/O sizes, duplicates the new context, synchronizes session passwords under `session_mutex`, updates multichannel state if needed, commits the new context into `cifs_sb->ctx`, updates mount flags, and triggers DFS remount handling when configured.

Cleanup frees all dynamically allocated strings, using `kfree_sensitive()` for passwords, and then frees the context object.

## Dependencies

The file depends on Linux `fs_context`, `fs_parser`, mount, parser, security, UTS name, and ctype helpers. CIFS dependencies include filesystem registration, global structures, protocol operations/values for dialect selection, unicode/path helpers, debug logging, superblock state, NTLM/security enums, RFC1002 constants, and optional DFS remount support.

## Integration points

- VFS mount API reaches this file through `smb3_init_fs_context()` and the installed `fs_context_operations`.
- `cifs_smb3_do_mount()` consumes the validated context to create the superblock.
- `cifs_sb_info->ctx` stores the committed context used later by file I/O, inode behavior, caching, symlink handling, and reconnect paths.
- `smb3_update_mnt_flags()` feeds `cifs_sb_flags()` used broadly by the CIFS client.
- Session state integration appears in password synchronization and multichannel channel-count updates during reconfigure.
- DFS support integrates through `dfs_cache_remount_fs()` behind `CONFIG_CIFS_DFS_UPCALL`.

## Risks

- Parser ownership is subtle: many cases consume `param->string`, and error paths must clear passwords/source strings without freeing transferred strings twice.
- `smb3_fs_context_dup()` and `smb3_cleanup_fs_context_contents()` must remain synchronized, or remount rollback and cleanup can leak or double-free strings.
- Reconfigure must preserve active-session invariants; allowing mutable UNC, identity, charset, security, or path-mode changes would corrupt existing session/superblock assumptions.
- Multichannel reconfiguration coordinates `session_mutex`, `ses_lock`, and scaling flags; missed ordering could race channel scaling or reconnect.
- Conflicting option handling for `multichannel` and `max_channels` is stateful and resets specification markers to support remount reuse.
- Some options are accepted but only warn or are ignored for compatibility, which can surprise users and tests if expected semantics are assumed.

## Test/build signals

- Build signals include configurations with and without `CONFIG_CIFS_COMPRESSION`, `CONFIG_CIFS_SWN_UPCALL`, `CONFIG_CIFS_ROOT`, `CONFIG_CIFS_FSCACHE`, `CONFIG_KEYS`, `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`, and `CONFIG_CIFS_DFS_UPCALL`.
- Parser tests should cover aliases, negated flags, empty user/password strings, malformed UNC values, source-to-UNC/prepath extraction, IP derivation, invalid numeric ranges, invalid dialect/security/cache/reparse/symlink values, multichannel/max_channels conflicts, and sensitive string cleanup on parse errors.
- Reconfigure tests should cover rejected immutable changes, password change during expired-password reconnect, password2 updates, rsize/wsize inheritance, rollback on allocation or session-sync failures, multichannel channel count changes, and mount flag recomputation.
