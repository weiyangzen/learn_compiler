# Research: sources/linux/fs/smb/server/transport_ipc.h

## Purpose
Declares the kernel-to-userspace IPC surface used by KSMBD management, authentication, and RPC code.

## Important APIs/Data Structures
Defines `KSMBD_IPC_MAX_PAYLOAD` as 4096 bytes. Declares login, extended login, tree connect, tree disconnect, logout, share config, SPNEGO, RPC open/close/write/read/ioctl, IPC ID allocation/free, init/release, and soft reset functions. It forward-declares session, share config, tree connect, and socket address types.

## Control Flow
Callers use these functions synchronously for request/response operations that require daemon decisions, except disconnect/logout-style notifications that only send an event and return send status.

## Dependencies
Includes Linux wait queue support and depends on IPC protocol structures defined in KSMBD management headers included by implementation users.

## Integration Points
Included by session setup, tree connect management, named pipe/RPC paths, SPNEGO authentication, startup/shutdown control, and server reset flows.

## Risks
The header exposes pointer-returning APIs where callers own response buffers allocated by the IPC implementation. Payload-size limits must be mirrored by callers to avoid oversized messages. RPC handle lifetime depends on matching `ksmbd_ipc_id_alloc` and `ksmbd_rpc_id_free`.

## Test/Build Signals
Compile coverage catches signature drift between management code and IPC implementation. Runtime signals include successful daemon-mediated login, share lookup, SPNEGO exchange, and named-pipe RPC transactions.
