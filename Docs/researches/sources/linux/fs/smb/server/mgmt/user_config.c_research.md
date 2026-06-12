# Research: sources/linux/fs/smb/server/mgmt/user_config.c

## Purpose
`user_config.c` retrieves and owns KSMBD user account configuration supplied by the userspace IPC daemon. It converts login responses into `struct ksmbd_user` objects used by authentication and session state.

## Important APIs/Data Structures
Public functions include `ksmbd_login_user()`, `ksmbd_alloc_user()`, `ksmbd_free_user()`, `ksmbd_anonymous_user()`, and `ksmbd_compare_user()`. The allocated user stores account name, uid/gid, flags, password hash, and optional supplementary groups from `ksmbd_login_response_ext`.

## Control Flow
Login sends an IPC request for an account, rejects responses without `KSMBD_USER_FLAG_OK`, optionally fetches extension data, and builds a user. Allocation duplicates the account name, password hash, and supplementary group payload. Freeing sends a logout IPC request and releases all dynamic fields. Comparison checks name and passkey equality for session reuse validation.

## Dependencies
It depends on IPC transport, netlink login response structures, KSMBD allocation/debug helpers, and Linux memory allocation APIs.

## Integration Points
NTLM/Kerberos authentication stores a `ksmbd_user` in each session. Session destruction frees it. `auth.c` reads `user_passkey()` and `user_name()` through the header helpers. Previous-session reconnect logic compares user identity with `ksmbd_compare_user()`.

## Risks
`ksmbd_compare_user()` assumes comparable passkey sizes; some callers check sizes first, but the helper itself does not. A malformed userspace extension with an excessive group count would stress allocation unless IPC size validation happens before this layer. Password hashes are freed with `kfree()` rather than sensitive wiping.

## Test/Build Signals
Runtime signals include successful login, unknown user rejection, guest/anonymous users, extension group import, logout IPC on free, and failed allocation cleanup paths.
