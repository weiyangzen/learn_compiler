# Research: sources/linux/fs/smb/server/mgmt/user_config.h

## Purpose
`user_config.h` defines the KSMBD in-kernel user object and inline accessors for user flags, identity, and password material. It declares the user lookup/allocation/free API implemented by `user_config.c`.

## Important APIs/Data Structures
`struct ksmbd_user` contains flags, uid/gid, account name, password hash length and pointer, supplementary group count, and supplementary group array. Inline helpers test/set flags, identify guests, return name/passkey/uid/gid, and provide a placeholder `set_user_guest()`. Public declarations cover login, allocation, freeing, anonymous-user detection, and comparison.

## Control Flow
Authentication code obtains a user through login or Kerberos allocation, then uses inline accessors during hash validation and authorization. Session teardown calls `ksmbd_free_user()`.

## Dependencies
It includes KSMBD `glob.h`, which brings in netlink flag definitions indirectly through common server headers in most users. The implementation relies on `ksmbd_netlink.h` login response structures.

## Integration Points
`auth.c`, `user_session.c`, `tree_connect.c`, and share/tree IPC requests use the user object to identify accounts and enforce guest/admin/read-only flags.

## Risks
The empty `set_user_guest()` is surprising and should not be assumed to mutate flags. Inline passkey access exposes raw password-hash memory, so callers must avoid logging or leaking it. Flag values must stay aligned with the userspace ABI.

## Test/Build Signals
Build signals include all authentication and session code compiling with the accessors. Runtime signals include guest flag behavior, anonymous account handling, uid/gid propagation to VFS credential overrides, and session cleanup freeing users.
