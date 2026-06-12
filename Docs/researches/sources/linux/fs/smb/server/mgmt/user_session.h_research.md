# Research: sources/linux/fs/smb/server/mgmt/user_session.h

## Purpose
Declares the ksmbd SMB session-management contract. It defines session, preauthentication, channel, tree-connect, RPC-handle, and reference-counting state used by the SMB server request path.

## Important APIs/Data Structures
- `struct ksmbd_session`: per-authenticated-session state, including dialect, client GUID, user pointer, signing/encryption flags, preauth hash, session key, channel xarray, tree connection xarray, RPC handles, SMB3 keys, file table, proc entry, and refcount.
- `struct channel`: binds a connection to a per-channel SMB3 signing key for multichannel/session channel tracking.
- `struct preauth_session`: stores SMB 3.1.1 preauthentication hash material and session id while session setup is in progress.
- Session flag helpers: `test_session_flag`, `set_session_flag`, and `clear_session_flag`.
- Lifecycle and lookup APIs: `ksmbd_smb2_session_create`, `ksmbd_session_destroy`, `ksmbd_session_lookup`, `ksmbd_session_lookup_all`, `ksmbd_session_register`, `ksmbd_sessions_deregister`, and `destroy_previous_session`.
- Resource APIs: tree connect id allocation/release, RPC open/close/method, and `ksmbd_user_session_get`/`ksmbd_user_session_put`.

## Control Flow
The header does not implement runtime flow beyond flag helpers. Callers create a session during SMB2 session setup, register it against a connection, look it up while processing signed or tree-bound requests, and eventually deregister/destroy it when the connection or session exits. Preauth sessions are allocated before full session establishment and resolved by id.

## Dependencies
- Linux hash table and xarray primitives.
- `smb_common.h` for SMB constants such as GUID and key sizes.
- `ntlmssp.h` for CIFS key sizing and authentication context compatibility.
- Forward-declared ksmbd types such as `ksmbd_conn`, `ksmbd_user`, and `ksmbd_file_table`.

## Integration Points
- `server.c` uses session references around request handling and deregisters sessions when a connection terminates.
- `oplock.c` stores the session pointer in `struct oplock_info` for break-notification work.
- SMB2 session setup, tree connect, signing, encryption, and preauthentication logic rely on the keys and state declared here.
- Proc integration is conditional through `proc_entry` and `create_proc_sessions`.

## Risks
- Refcount and xarray ownership bugs can cause use-after-free, leaked sessions, or stale tree/RPC handles.
- Signing/encryption key fields are security-sensitive and must stay synchronized with dialect and channel state.
- Multichannel state is protected by `chann_lock`; callers must respect locking around `ksmbd_chann_list`.
- Preauth hash length and lifetime must match SMB 3.1.1 negotiation/session setup requirements.

## Test/Build Signals
- Kernel build catches structure/API mismatches across session, server, and SMB2 code.
- SMB2/SMB3 session setup, reconnect, multichannel, signing, encryption, RPC, and tree-connect tests exercise the declared contract.
- Procfs-enabled builds should validate session proc creation and cleanup paths.
