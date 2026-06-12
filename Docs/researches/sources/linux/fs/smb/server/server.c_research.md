# Research: sources/linux/fs/smb/server/server.c

## Purpose
Implements the ksmbd module/server lifecycle, global server configuration, sysfs control surface, connection callbacks, and central request-processing pipeline.

## Important APIs/Data Structures
- `struct ksmbd_server_config server_conf`: global mutable server configuration and state.
- `ksmbd_set_netbios_name`, `ksmbd_set_server_string`, `ksmbd_set_work_group`, and matching getters.
- Request pipeline: `check_conn_state`, `__process_request`, `__handle_ksmbd_work`, `handle_ksmbd_work`, and `queue_ksmbd_work`.
- Connection callbacks: `ksmbd_server_process_request`, `ksmbd_server_terminate_conn`, and `ksmbd_server_tcp_callbacks_init`.
- Control work: `server_ctrl_struct`, `server_ctrl_handle_init`, `server_ctrl_handle_reset`, and `__queue_ctrl_work`.
- Sysfs class attributes: `stats`, `kill_server`, and `debug`.
- Module lifecycle: `ksmbd_server_init`, `ksmbd_server_shutdown`, and `ksmbd_server_exit`.

## Control Flow
Module init registers the control class, proc entries, connection callbacks, configuration, work pools, file cache, IPC, global file table, inode hash, crypto, workqueue, and connection workqueue in order with staged cleanup on failure. Incoming connection data is wrapped in `ksmbd_work`, queued, processed by the worker, validated/decrypted if needed, dispatched through the negotiated dialect's command table, signed/encrypted as needed, and written back. Reset and init commands run on `system_long_wq` under `ctrl_lock`; hard kill invokes reset synchronously. Shutdown reverses module resources and exit drains deferred RCU/connection work before releasing inode hash state.

## Dependencies
- `glob.h`, `oplock.h`, `misc.h`, `server.h`, SMB status/common headers, `connection.h`, IPC transport, session management, crypto, auth, and stats.
- Linux workqueue, sysfs, module, scheduler signal, and synchronization APIs.
- Dialect operation tables supplied by SMB2/SMB3 ops and command handlers.

## Integration Points
- Transport layer calls registered process/terminate callbacks.
- SMB2/SMB3 operation tables are used through `conn->ops` for validation, session/tcon lookup, signing, encryption, credits, and command dispatch.
- Session and lease cleanup are triggered on connection termination.
- Procfs and sysfs expose state, stats, debug toggles, and reset controls.

## Risks
- The request path combines decryption, validation, session lookup, tree lookup, command dispatch, credit accounting, signing, preauth hashing, encryption, and cleanup; ordering mistakes can become security or interop bugs.
- Module init error unwinding must remain paired with successful setup steps.
- `server_conf` is global and partly updated asynchronously; state checks rely on `READ_ONCE`/`WRITE_ONCE` and `ctrl_lock`.
- Hard reset tears down transports, durable scavenger, IPC state, and config while other work may be active.

## Test/Build Signals
- Kernel build catches missing subsystem init/cleanup symbols and dialect ops.
- Module load/unload, reset, hard kill, and repeated init/reset tests exercise lifecycle ordering.
- SMB2/SMB3 traffic with signing, encryption, compound requests, invalid sessions/tree ids, and disconnects tests the request pipeline.
- Sysfs and procfs smoke tests validate exported state and debug toggles.
