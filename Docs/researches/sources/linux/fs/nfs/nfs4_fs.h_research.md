# Research: sources/linux/fs/nfs/nfs4_fs.h

## Purpose

This header is the central NFSv4 client contract for the files in this subset. It defines NFSv4 state machinery, minor-version operation hooks, stateid helpers, recovery interfaces, and declarations for NFSv4 client setup, namespace traversal, procedure calls, state management, pNFS, callbacks, sysctls, and NFSv4.2 xattr cache integration.

## Important APIs and Data Structures

- `enum nfs4_client_state` defines bits used by the client state manager for lease, reclaim, session reset, migration, delegation, and recall workflows.
- `struct nfs4_minor_version_ops` abstracts behavior that differs across NFSv4.0, v4.1, and v4.2, including client/session init, stateid matching, recovery, sequence slots, and migration.
- `struct nfs_seqid_counter` and `struct nfs_seqid` model ordered once-only RPC sequences for state-changing operations.
- `struct nfs4_state_owner`, `struct nfs4_lock_state`, and `struct nfs4_state` represent open-owner, lock-owner, and per-inode NFSv4 open/lock/delegation state.
- `struct nfs4_exception` carries retry/recovery context for synchronous procedure wrappers.
- Inline helpers include state-protection credential switching, stateid copy/match/ordering helpers, and xattr-cache no-op fallback when v4.2 is disabled.
- Declarations expose procedure helpers such as `nfs4_call_sync()`, `nfs4_handle_exception()`, `nfs4_set_rw_stateid()`, client creation/destruction, namespace submounting, and NFSv4.2 xattr cache functions.

## Control Flow

This file does not execute control flow directly beyond inline helpers, but it defines how the NFSv4 subsystem coordinates. Procedure files create `nfs4_exception` objects and call `nfs4_handle_exception()` to decide whether state recovery requires retry. State-changing calls use sequence counters and stateids declared here. Client code consults `nfs_v4_minor_ops[]` to run minor-version-specific initialization and shutdown. The state-protection inline helpers may switch an RPC message to machine credentials for operations protected by the server's SP4 mode.

Stateid helpers compare full stateids, only the `other` field, or sequence ordering with wraparound handling. These helpers are used by pNFS and procedure paths to decide whether a server response refers to the current state, an older state, or a recoverable stale state.

## Dependencies

The header depends on Linux seqlocks and file locking, generic NFS structures from included NFS headers, RPC types, credentials, pNFS structures, and compile-time configuration symbols such as `CONFIG_NFS_V4`, `CONFIG_NFS_V4_0`, `CONFIG_NFS_V4_2`, and `CONFIG_SYSCTL`. It forward-declares many structures to reduce include coupling.

## Integration Points

- `nfs42proc.c`, `nfs4client.c`, `nfs4file.c`, `nfs4getroot.c`, `nfs4idmap.c`, and `nfs4namespace.c` all include this header or rely on declarations from it.
- The file exports the NFSv4.2 xattr cache prototypes implemented in `nfs42xattr.c`.
- It declares namespace entry points implemented in `nfs4namespace.c` and client lifecycle entry points implemented in `nfs4client.c`.
- It ties the procedure layer to `nfs4_procedures[]`, the global NFSv4 RPC procedure table.

## Risks

Because this header defines shared structures and inline stateid semantics, small changes can affect the whole NFSv4 client. Stateid comparison helpers are especially sensitive to NFS protocol sequence wraparound rules. Conditional compilation must preserve valid stubs when NFSv4 or NFSv4.2 is disabled. State-protection helpers alter credentials and RPC clients in-place, so callers must pass mutable message/client pointers and understand when machine credentials are expected. Structure layout changes may affect many source files outside this subset.

## Test/Build Signals

Build signals include compiling with `CONFIG_NFS_V4` disabled, with NFSv4.0 minimum support, and with `CONFIG_NFS_V4_2` enabled/disabled. Runtime signals are indirect: successful NFSv4 mounts, open/close/lock recovery, lease renewal, pNFS stateid recovery, machine-credential protected operations, and NFSv4.2 xattr cache availability all validate contracts declared here.
