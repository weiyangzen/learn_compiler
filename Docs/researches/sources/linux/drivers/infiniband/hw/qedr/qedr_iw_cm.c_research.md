# Research: sources/linux/drivers/infiniband/hw/qedr/qedr_iw_cm.c

## Purpose
`qedr_iw_cm.c` implements qedr's iWARP connection-management callbacks for RDMA CM. It converts ib_core iWARP listen/connect/accept/reject requests into QED iWARP firmware operations, translates QED CM events back into `iw_cm_event` or `ib_event`, resolves network addressing, and manages endpoint/QP lifetimes.

## Important APIs/Data Structures
- Public callbacks: `qedr_iw_connect`, `qedr_iw_create_listen`, `qedr_iw_destroy_listen`, `qedr_iw_accept`, `qedr_iw_reject`, `qedr_iw_qp_add_ref`, `qedr_iw_qp_rem_ref`, and `qedr_iw_get_qp`.
- Private event helpers: `qedr_iw_mpa_request`, `qedr_iw_issue_event`, `qedr_iw_close_event`, `qedr_iw_qp_event`, `qedr_iw_disconnect_event`, passive/active complete handlers, `qedr_iw_mpa_reply`, and `qedr_iw_event_handler`.
- Lifetime structs: `struct qedr_iw_listener`, `struct qedr_iw_ep`, and local `struct qedr_discon_work`.
- Address helpers: IPv4/IPv6 sockaddr filling, VLAN lookup, route/neighbor lookup, and xarray QP lookup with kref acquisition.

## Control Flow
- Listen creation allocates a listener, references the `iw_cm_id`, fills `qed_iwarp_listen_in` from IPv4 or IPv6 local address and VLAN, calls `iwarp_create_listen`, and stores the QED handle in `cm_id->provider_data`.
- Active connect validates ports, allocates an endpoint, loads and references the QP from `dev->qps`, references the CM ID, fills `qed_iwarp_connect_in` with addressing, VLAN, MSS, private data, ORD/IRD, MACs, callback context, and QP handle, sets the wait-for-connect flag, and calls `iwarp_connect`.
- Passive accept loads the selected QP, binds it to the endpoint from `provider_data`, fills `qed_iwarp_accept_in`, sets the wait flag, and calls `iwarp_accept`; reject sends private data through `iwarp_reject` without attaching a QP.
- QED events enter `qedr_iw_event_handler`, which dispatches MPA request/reply, active/passive complete, disconnect, close, QP error, and terminate events. Most successful connection events complete `qp->iwarp_cm_comp` and call the CM ID event handler.
- Disconnect events allocate work, take an endpoint ref, and run on `dev->iwarp_wq`; the worker sends `IW_CM_EVENT_DISCONNECT`, modifies the QP to SQD or ERR, completes the QP CM completion, and drops the endpoint ref.

## Dependencies
- Depends on Linux IPv4/IPv6 routing, neighbor, UDP/TCP/IP headers, netdevice/VLAN helpers, RCU, workqueues, krefs, xarray QP lookup, and RDMA iWARP CM types.
- Calls QED iWARP operations through `dev->ops`: connect, create/destroy listen, accept, reject, send RTR, and RDMA QP modify.
- Uses `qedr.h` for device/QP/endpoint structures, protocol flags, logging, and container helpers.

## Integration Points
- Registered in `main.c` through `qedr_iw_dev_ops` as the iWARP-specific `ib_device_ops` connection callbacks.
- Cooperates with QP creation/destruction in verbs code via `dev->qps`, QP krefs, `iwarp_cm_comp`, `qp_rel_comp`, and `iwarp_cm_flags`.
- Uses `iw_cm_id->provider_data` to connect listen/request events to listener or endpoint state.
- Network integration resolves remote MAC addresses from kernel routes/neighbors before asking firmware to connect.

## Risks
- Endpoint, CM ID, and QP references are intertwined; missed `add_ref`, `rem_ref`, or `kref_put` paths can leak or use freed state.
- Disconnect is deferred to a workqueue, so ordering with close events and QP destruction depends on endpoint refs and wait flags.
- Neighbor lookup can trigger resolution but still return success without a valid MAC if the neighbor was not `NUD_VALID`; callers rely on the filled MAC being valid.
- IPv6 support is conditional; fallback paths treat addresses as IPv4 when IPv6 is disabled.
- The wait-for-connect/disconnect bit flags prevent duplicate transitions but can return `-ENODEV`/`-EINVAL` during races with destroy.

## Test/Build Signals
- Build with and without `CONFIG_IPV6` to cover conditional IPv6 branches.
- iWARP active/passive connection tests should cover connect, accept, reject, private data, ORD/IRD, disconnect, close, and failed connect paths.
- Stress tests should create/destroy QPs and CM IDs concurrently with connect/disconnect events to validate krefs and completions.
- Network tests should cover VLAN, IPv4, IPv6, unresolved neighbor, and MTU-derived MSS behavior.
