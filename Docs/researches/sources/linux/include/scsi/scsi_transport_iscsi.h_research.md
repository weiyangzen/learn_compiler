# Research: sources/linux/include/scsi/scsi_transport_iscsi.h

## Purpose
`scsi_transport_iscsi.h` defines the iSCSI transport class API. It covers transport registration, session/connection/endpoints, sysfs class objects, netlink/control-plane events, offload hooks, BSG, iface objects, CHAP/flashnode management, and readiness/blocking helpers.

## Important APIs/Data Structures
- `struct iscsi_transport` is the transport callback template for creating/destroying sessions and connections, binding, starting/stopping, parameter access, PDU send/receive, task init/xmit/cleanup, endpoint connect/poll/disconnect, discovery, iface/path setup, BSG, ping, CHAP, flashnode, host stats, and protection checks.
- `struct iscsi_cls_conn` represents a class connection with endpoint mutex, flags, cleanup work, state, and driver-private data.
- `struct iscsi_cls_session` represents a class session with block/unblock/scan/unbind/destroy work, recovery timeout, target ID/state, creator PID, and driver-private data.
- `struct iscsi_cls_host`, `struct iscsi_endpoint`, `struct iscsi_iface`, `struct iscsi_bus_flash_session`, and `struct iscsi_bus_flash_conn` model host attributes, endpoints, network interfaces, and firmware boot/session entries.
- APIs register transports, post connection/login/host/ping events, allocate/add/remove sessions and connections, block/unblock sessions, create/destroy endpoints and ifaces, and manage flashnodes.

## Control Flow
An iSCSI transport registers a callback template, creates class sessions and connections on request, binds connections to endpoints, starts/stops them, and exchanges PDUs through transport callbacks. Recovery work blocks sessions, times out recovery, and unblocks or destroys sessions. Control-plane events notify userspace, while flashnode and CHAP operations manage firmware-backed configuration.

## Dependencies
The header depends on Linux device/list/mutex infrastructure, `iscsi_if.h` for netlink parameters/events, SCSI hosts/commands, socket addresses, and BSG jobs.

## Integration Points
It is the public class interface consumed by `libiscsi.h` software initiator code and hardware offload drivers. It bridges kernel iSCSI sessions to userspace control tools, sysfs devices, BSG, network endpoints, and SCSI target scanning.

## Risks
Session and connection state machines involve multiple work items and endpoint locks; teardown ordering is critical. Parameter callbacks must return `-ENODATA` for unsupported parameters consistently. Flashnode and CHAP APIs carry persistent/credential data and need careful validation. Offload PDU parsing must keep ITT age/index handling synchronized with `libiscsi`.

## Test/Build Signals
Build signals include software and hardware iSCSI transports. Runtime signals include transport registration, session/connection lifecycle, login events, parameter get/set, endpoint connect/disconnect, recovery timeout, blocking/unblocking SCSI EH, iface creation, ping completion, BSG request handling, and flashnode operations.
