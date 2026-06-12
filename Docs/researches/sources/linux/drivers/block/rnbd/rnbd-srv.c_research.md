# Research: sources/linux/drivers/block/rnbd/rnbd-srv.c

## Purpose
This is the RNBD server implementation. It listens for RTRS connections, negotiates RNBD protocol version, opens local block devices on demand, translates RNBD I/O messages into bios, enforces access-mode rules, exposes session state, and cleans up session/device bindings on close or disconnect.

## Important APIs/Data Structures
- Global state includes `port_nr`, `dev_search_path`, `sess_list`, `dev_list`, and locks protecting those registries.
- `struct rnbd_io_private` ties a submitted bio to the originating RTRS operation and session-device binding so completion can respond to the client.
- `process_rdma` converts `RNBD_MSG_IO` into a bio using `rnbd_to_bio_flags`, submits it, and completes via `rnbd_dev_bi_end_io`.
- `rnbd_get_sess_dev`, `rnbd_sess_dev_alloc`, `rnbd_put_sess_dev`, and `rnbd_destroy_sess_dev` implement the device-ID registry and lifetime rules for per-session bindings.
- `rnbd_srv_get_or_create_srv_dev` plus `rnbd_srv_check_update_open_perm` enforce RO/RW/migration open-count semantics on shared backing devices.
- `process_msg_sess_info`, `process_msg_open`, and `process_msg_close` implement the control-plane protocol.
- Module init/exit wrap `rtrs_srv_open/close` and sysfs setup/teardown.

## Control Flow
At load time the module opens an RTRS server context and creates top-level sysfs files. When RTRS reports a new connection, `create_sess` allocates `rnbd_srv_session`, records queue depth, and publishes it as session-private data. `RNBD_MSG_SESS_INFO` negotiates protocol version. `RNBD_MSG_OPEN` validates the path, expands `dev_search_path` with optional `%SESSNAME%`, opens the local block device, finds or creates shared server-device state, allocates a per-session binding with a unique device ID, creates sysfs nodes, and fills an `OPEN_RSP` with queue and geometry details. `RNBD_MSG_IO` resolves the device ID, allocates a bio, maps request metadata, and completes by replying through RTRS. `RNBD_MSG_CLOSE` or disconnect tears down the sysfs entry and eventually the binding, with `keep_id` support to avoid immediate ID reuse after forced close.

## Dependencies
Uses the Linux block layer, bio APIs, files/block-device open helpers, xarray/kref synchronization, module parameters, and the RTRS server API. Tracepoint hooks from `rnbd-srv-trace.h` instrument the major protocol transitions.

## Integration Points
`rnbd-proto.h` is the shared protocol contract with the client. `rnbd-srv-sysfs.c` provides introspection and force-close controls. RTRS callbacks drive session lifecycle and all message ingress.

## Risks
Path handling and access control are the key policy surfaces: the code blocks `..`, prepends `dev_search_path`, and optionally namespaces by session, but any misconfiguration of that prefix affects what clients can open. Lifetime management is also complex because bios can outlive the control-plane object that created them, so `kref`, `xarray`, and RCU ordering must stay correct. Forced close with `keep_id` is another subtle area because it trades cleanup simplicity for reconnect compatibility.

## Test/Build Signals
Like the client, server init uses `BUILD_BUG_ON` to verify message sizes. Operational correctness depends on successful session creation, clean open/close negotiation, trace visibility, and correct bio completion/error reporting under disconnects and forced closes.
