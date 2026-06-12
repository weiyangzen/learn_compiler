# Research: sources/linux/net/appletalk/ddp.c

## Purpose
`ddp.c` implements the core AppleTalk Datagram Delivery Protocol stack: PF_APPLETALK sockets, interface and route management, packet receive/forwarding, packet transmit, ioctls, SNAP/LocalTalk/PPP handlers, and module init/exit.

## Important APIs and Data Structures
Global protocol structures include `ddp_dl` and `aarp_dl` datalink clients, `atalk_sockets`, `atalk_routes`, `atalk_interfaces`, and `atrtr_default`, each with appropriate locking. `ddp_proto` defines the socket protocol object, `atalk_family_ops` registers PF_APPLETALK, and `atalk_dgram_ops` provides socket operations.

Key helpers are `atalk_search_socket()`, `atalk_find_or_insert_socket()`, `atif_add_device()`, `atif_probe_device()`, `atrtr_find()`, `atrtr_create()`, `atrtr_delete()`, `atalk_rcv()`, `ltalk_rcv()`, `atalk_sendmsg()`, and `atalk_recvmsg()`.

## Control Flow
Initialization registers the protocol, socket family, SNAP DDP client, LocalTalk and PPP packet handlers, netdevice notifier, AARP, procfs, and sysctl support. Exit unwinds those registrations.

Interface ioctls add or remove AppleTalk addresses. `SIOCSIFADDR` validates device type and phase, creates or updates an interface, performs AARP probing, installs direct routes, and joins the AARP multicast address. Route ioctls add or remove entries from the global route table.

Receive flow enters `atalk_rcv()` from SNAP/PPP or through `ltalk_rcv()` after short-header expansion. It validates length and checksum, finds a local interface, routes packets not addressed locally, then queues matching packets to sockets. Transmit flow in `atalk_sendmsg()` autobinds as needed, chooses a route, builds a DDP header, computes checksum unless disabled, handles local broadcast loopback, and sends via `aarp_send_ddp()`.

## Dependencies
The file depends on Linux socket core, datalink/SNAP registration, network device notifier APIs, rtnl locking for interface ioctls, AARP functions, proc/sysctl helpers, route structures, capability checks, and sk_buff checksum/data helpers.

## Integration Points
It exports `atrtr_get_dev()` and `atalk_find_dev_addr()` for other AppleTalk-aware code. It drives the AppleTalk module lifecycle and calls into AARP, procfs, and sysctl submodules. Packet integration occurs through SNAP client registration and `dev_add_pack()` for LocalTalk and PPP AppleTalk ethertypes.

## Risks
The implementation is init-net-only and uses global lists. Lock ordering is documented as routes lock before interface lock; violations would risk deadlocks. Socket and route lookup paths hold raw rwlocks, while ioctls mix rtnl and protocol locks. Receive forwarding rewrites skbs and must maintain headroom and shared-buffer safety. Module init failure unwind must remain exactly ordered.

## Test and Build Signals
Build signals include `CONFIG_ATALK`, `CONFIG_LLC`, optional `CONFIG_PROC_FS`, `CONFIG_SYSCTL`, and `CONFIG_COMPAT`. Runtime tests should cover PF_APPLETALK socket bind/connect/send/recv, route add/delete ioctls, interface address ioctls, AARP probe failures, LocalTalk short-header expansion, PPP AppleTalk receive, checksum rejection, module load/unload, and proc/sysctl visibility.
