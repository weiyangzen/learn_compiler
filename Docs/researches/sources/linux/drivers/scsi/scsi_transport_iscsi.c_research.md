# Research: sources/linux/drivers/scsi/scsi_transport_iscsi.c

## Purpose

`scsi_transport_iscsi.c` implements the Linux SCSI iSCSI transport class. It provides the common kernel-side objects, sysfs attributes, netlink control plane, event delivery, and lifecycle helpers used by software and offload iSCSI low-level drivers. The file bridges SCSI core objects (`Scsi_Host`, `scsi_target`, `scsi_device`) with iSCSI-specific sessions, connections, endpoints, firmware flash nodes, interface parameters, host parameters, and userspace control through `NETLINK_ISCSI`.

## Important APIs and Data Structures

- `struct iscsi_internal` wraps the exported `scsi_transport_template`, the registered `struct iscsi_transport`, a registration-list node, a transport `device`, and separate `transport_container`s for connection and session attributes.
- Endpoint management is built around `struct iscsi_endpoint`, `iscsi_ep_idr`, and `iscsi_ep_idr_mutex`. Public helpers include `iscsi_create_endpoint()`, `iscsi_destroy_endpoint()`, `iscsi_lookup_endpoint()`, and `iscsi_put_endpoint()`.
- Interface devices are represented by `struct iscsi_iface` and created with `iscsi_create_iface()`. Attribute macros expose IPv4, IPv6, generic network, and iSCSI interface parameters through transport callbacks such as `get_iface_param()`.
- Flash-node support uses `struct iscsi_bus_flash_session`, `struct iscsi_bus_flash_conn`, `iscsi_flashnode_bus`, and helpers such as `iscsi_create_flashnode_sess()`, `iscsi_create_flashnode_conn()`, `iscsi_find_flashnode_sess()`, and `iscsi_destroy_all_flashnode()`.
- Session and connection state are represented by `struct iscsi_cls_session` and `struct iscsi_cls_conn`, tracked globally in `sesslist`/`connlist` under `sesslock`/`connlock`. Public lifecycle APIs include `iscsi_alloc_session()`, `iscsi_add_session()`, `iscsi_remove_session()`, `iscsi_free_session()`, `iscsi_alloc_conn()`, `iscsi_add_conn()`, `iscsi_remove_conn()`, `iscsi_get_conn()`, and `iscsi_put_conn()`.
- State-management APIs include `iscsi_session_chkready()`, `iscsi_is_session_online()`, `iscsi_block_session()`, `iscsi_unblock_session()`, `iscsi_block_scsi_eh()`, and `iscsi_force_destroy_session()`.
- Event APIs include `iscsi_recv_pdu()`, `iscsi_offload_mesg()`, `iscsi_conn_error_event()`, `iscsi_conn_login_event()`, `iscsi_post_host_event()`, `iscsi_ping_comp_event()`, and `iscsi_session_event()`.
- Registration APIs are `iscsi_register_transport()` and `iscsi_unregister_transport()`, which allocate transport-private state and register host, connection, and session attribute containers.

## Control Flow

Module initialization registers the iSCSI transport, endpoint, and interface classes; SCSI transport classes for hosts, sessions, and connections; the flashnode bus; a netlink socket; and the connection-cleanup workqueue. Exit unwinds these resources in reverse.

Driver registration starts at `iscsi_register_transport()`. It rejects duplicate transport registrations, creates the transport device under `iscsi_transport`, installs the transport-level sysfs group, registers host/session/connection containers, and adds the transport to the global list. Unregistration holds `rx_queue_mutex`, removes the transport from the list, unregisters containers, removes sysfs state, and unregisters the transport device.

Session creation is split between generic allocation and transport-specific construction. `iscsi_alloc_session()` initializes state, work items, locking, private driver data, and the parent `Scsi_Host` reference. `iscsi_add_session()` assigns a session id, creates a per-session workqueue, allocates or records a target id, publishes the device and transport attributes, adds the session to `sesslist`, and emits `ISCSI_KEVENT_CREATE_SESSION`. Removal cancels or flushes block, recovery, scan, and unbind work; marks the session free; unblocks the SCSI target; removes any remaining connection children; unregisters transport state; destroys the workqueue; and deletes the device.

Connection lifecycle mirrors the session path. `iscsi_alloc_conn()` initializes per-connection locking, endpoint mutex state, cleanup work, transport pointer, connection id, and parent session reference. `iscsi_add_conn()` publishes the connection and puts it on `connlist`; `iscsi_remove_conn()` removes it from the list and unregisters the device.

Userspace control enters through `iscsi_if_rx()`, which serializes processing with `rx_queue_mutex`, validates netlink message shape and credentials, calls `iscsi_if_recv_msg()` for each message, and sends a reply when required. `iscsi_if_recv_msg()` resolves the transport from `transport_handle`, pins the module owner, computes the remaining payload length, and dispatches commands for session creation/destruction, connection binding/start/stop/PDU send, endpoint connect/poll/disconnect, target discovery, parameter setting, CHAP, flashnode operations, ping, path updates, and host statistics.

Connection error handling coordinates userspace recovery with kernel cleanup. `iscsi_conn_error_event()` marks the cleanup bit and queues `cleanup_work` only for bound/up connections, then emits a netlink event. `iscsi_cleanup_conn_work_fn()` disconnects endpoints, handles shutdown recovery timeout policy, and calls `stop_conn()`. User-triggered stop operations synchronize with this path through `conn->ep_mutex` and `ISCSI_CLS_CONN_BIT_CLEANUP`.

Sysfs attributes are generated by macros and visibility callbacks. Connection, session, host, interface, and flashnode attributes map each visible file to a transport parameter enum and then defer visibility and data retrieval to `attr_is_visible()` or transport callback methods.

## Dependencies

This file depends on the SCSI core, SCSI transport class infrastructure, device model, sysfs, bsg, netlink, IDR/IDA allocation, workqueues, spinlocks, mutexes, and tracepoints. Key included interfaces are `scsi_transport_iscsi.h`, `iscsi_if.h`, `scsi_bsg_iscsi.h`, `scsi_host.h`, `scsi_device.h`, and `scsi_transport.h`. Runtime behavior depends heavily on function pointers supplied by `struct iscsi_transport`, including session/connection creation, endpoint operations, parameter accessors, BSG requests, CHAP and flashnode operations, statistics, and host/path management.

## Integration Points

- Low-level iSCSI drivers call `iscsi_register_transport()` to receive a `scsi_transport_template` that they attach to hosts.
- Drivers allocate and publish sessions, connections, endpoints, interfaces, and flashnodes through the exported helper APIs.
- Userspace iSCSI tooling communicates over `NETLINK_ISCSI`; the file both accepts commands and multicasts kernel events to `ISCSI_NL_GRP_ISCSID` and `ISCSI_NL_GRP_UIP`.
- Sysfs exposes host, session, connection, interface, endpoint, transport, and flashnode state to management tools.
- BSG host queues allow vendor host requests when the transport implements `bsg_request()`.
- SCSI scanning and target removal are invoked through `scsi_scan_target()`, `scsi_remove_target()`, `scsi_block_targets()`, and `scsi_target_unblock()`.

## Risks

- The file has several concurrent ownership paths: userspace netlink commands, connection-error cleanup work, shutdown forced destroy, session workqueues, sysfs reads/writes, and transport unregister. The most delicate paths are endpoint/connection cleanup and asynchronous session destruction.
- The global `sesslist` and `connlist` lookups return pointers after dropping spinlocks, so correctness depends on higher-level lifecycle ordering and device references taken elsewhere.
- Netlink payload validation must stay aligned with every `iscsi_uevent` union member. Any new command that omits length, string termination, or capability checks could expose kernel memory or call transport callbacks with malformed data.
- Sysfs attribute visibility tables are long and manually mapped. A swapped enum or attribute can expose the wrong parameter; the session visibility block includes especially easy-to-misread username/password mappings.
- Several transport callbacks are optional. New call sites must preserve the existing `-ENOSYS`, `-EINVAL`, or no-op behavior when a transport does not implement a capability.
- Workqueue and module-owner ordering matters. Transport callbacks are called after `try_module_get()` in netlink paths, but exported helpers can be invoked directly by drivers.

## Test and Build Signals

- Build coverage should include this file as part of the SCSI iSCSI transport configuration and verify exported symbols resolve for software and hardware iSCSI drivers.
- Runtime smoke signals include successful module load message with `ISCSI_TRANSPORT_VERSION`, class registration under `/sys/class/iscsi_transport`, endpoint device creation, and netlink socket availability for `NETLINK_ISCSI`.
- Functional checks should exercise session create/add/remove, connection bind/start/stop/destroy, endpoint connect/disconnect, sysfs attribute visibility, manual scan, recovery timeout, and error-event cleanup.
- Negative tests should include malformed netlink messages, missing transport callbacks, invalid session/connection ids, unavailable hosts, endpoint handles that do not exist, and concurrent user stop versus kernel connection-error cleanup.
- BSG and flashnode paths need separate coverage because they are optional and depend on transport callback support.
