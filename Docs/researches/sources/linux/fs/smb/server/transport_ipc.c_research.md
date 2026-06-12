# Research: sources/linux/fs/smb/server/transport_ipc.c

## Purpose
Implements KSMBD's generic-netlink IPC channel to the userspace daemon for startup configuration, authentication, share configuration, tree connect, SPNEGO, RPC, logout, heartbeat, and reset handling.

## Important APIs/Data Structures
Core local structures are `struct ksmbd_ipc_msg` and `struct ipc_msg_table_entry`. Exported request APIs include login, extended login, share config, tree connect/disconnect, logout, SPNEGO, RPC open/read/write/ioctl/close, ID allocation/free, init/release, and soft reset. A hash table maps request handles to wait queues and responses.

## Control Flow
Startup messages validate netlink version and apply server configuration, including protocol bounds, sizes, interfaces, and IPC timeout. Request functions allocate a message, assign a handle, publish a wait entry, unicast to the daemon, wait up to `IPC_WAIT_TIMEOUT`, validate response size, then remove the wait entry.

## Dependencies
Uses Linux generic netlink, IDA, wait queues, delayed work, net namespace APIs, KSMBD management structures, TCP/RDMA startup hooks, and `server_conf`.

## Integration Points
Authentication and share/session management call into this file whenever kernel SMB processing needs userspace policy or RPC service handling. Heartbeat failures queue server reset work.

## Risks
Response validation is security-critical because daemon payloads control flexible sizes. Handle matching and hash-table locking must prevent use-after-free around waiters. Startup reconnection and heartbeat paths mutate global daemon state.

## Test/Build Signals
Signals include netlink family registration, daemon version mismatch rejection, startup configuration application, login/share/tree connect request round trips, oversized payload rejection, heartbeat timeout reset, and RPC payload validation.
