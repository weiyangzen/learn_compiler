# Research: sources/linux/net/vmw_vsock/af_vsock.c

## Purpose
`af_vsock.c` implements the AF_VSOCK protocol family core. It provides socket creation, bind/connect/listen/accept/send/receive/shutdown/poll/ioctl operations, global bound and connected socket tables, transport selection and registration, namespace policy sysctls, and the `/dev/vsock` local CID ioctl.

## Important APIs/Data Structures
- `struct proto vsock_proto` and `struct net_proto_family vsock_family_ops`: kernel socket-family registration for `AF_VSOCK`.
- `vsock_bind_table`, `vsock_connected_table`, `vsock_table_lock`: global lookup tables for bound, unbound, and connected sockets.
- `transport_h2g`, `transport_g2h`, `transport_dgram`, `transport_local`, protected by `vsock_register_mutex`: registered transport slots by communication direction/capability.
- Exported helpers: `vsock_assign_transport`, `vsock_find_bound_socket*`, `vsock_find_connected_socket*`, `vsock_insert_connected`, `vsock_remove_sock`, `vsock_create_connected`, `vsock_stream_has_data`, `vsock_stream_has_space`, `vsock_data_ready`, `vsock_core_register`, and `vsock_core_unregister`.
- `vsock_dgram_ops`, `vsock_stream_ops`, `vsock_seqpacket_ops`: `proto_ops` tables implementing userspace socket semantics.
- Sysctl state in `struct net->vsock`: `ns_mode`, `child_ns_mode`, and `g2h_fallback`.

## Control Flow
Module initialization initializes hash tables, registers `/dev/vsock`, registers the socket protocol, registers `AF_VSOCK`, and installs per-network-namespace sysctls. `vsock_create()` selects the operation table by socket type and allocates a `struct vsock_sock`; datagram sockets receive a transport immediately, while stream and seqpacket sockets get one during connect or incoming connection handling.

Bind validates local CIDs and ports, auto-allocates ephemeral ports when requested, and places connectible sockets into the bound hash table. Connectible connect paths assign a transport based on remote CID and flags, auto-bind if necessary, send a transport connection request, then wait for state changes or timeout. Listener paths create pending sockets for incoming transport requests; when a transport completes the handshake, the child socket moves from pending to the accept queue. Send and receive paths are transport-agnostic loops that ask the selected `struct vsock_transport` for space, enqueue/dequeue bytes or seqpacket messages, and invoke notification callbacks around blocking and data movement.

Release and destruction remove sockets from lookup tables, ask the transport to release resources, purge queues, deassign transport modules, and drop credentials. The core also exposes `vsock_core_register()` and `vsock_core_unregister()` so transports can occupy capability slots and be selected by later sockets.

## Dependencies
This file depends on kernel socket infrastructure, net namespaces, sysctl, miscdevice registration, wait queues, workqueues, `struct vsock_sock` and `struct vsock_transport` from `<net/af_vsock.h>`, address helpers from `<net/vsock_addr.h>`, and UAPI definitions from `linux/vm_sockets.h`. Optional BPF sockmap support is included when `CONFIG_BPF_SYSCALL` is enabled.

## Integration Points
Transport modules integrate by filling a `struct vsock_transport` and calling `vsock_core_register()` with feature flags. Packet receive paths in transport modules call lookup and queue helpers here to find sockets, create connected children, move sockets into tables, and wake accept/read/write waiters. Userspace integrates through `socket(AF_VSOCK, ...)`, socket options such as `SO_VM_SOCKETS_BUFFER_SIZE`, ioctls such as `IOCTL_VM_SOCKETS_GET_LOCAL_CID`, `/dev/vsock`, and namespace sysctls under `net/vsock`.

## Risks
The largest risks are lifetime and locking regressions: sockets are referenced by global tables, pending lists, accept queues, delayed work, and transport callbacks. Transport reassignment must not drop module references too early. Namespace mode controls CID reachability, so policy mistakes can leak connectivity between local and global namespaces. Stream and seqpacket send/receive paths rely on transport callbacks being internally consistent about advertised space, high water marks, and shutdown state. Connect timeout and pending cleanup work must pair `sock_hold()` and `sock_put()` correctly.

## Test/Build Signals
Build signals include successful compilation of the `vsock` module with and without `CONFIG_BPF_SYSCALL`. Runtime signals include creating stream, seqpacket, and datagram sockets; binding fixed and ephemeral ports; connect timeout behavior; listener accept queue behavior; shutdown and poll readiness; socket options and `SIOCINQ`/`SIOCOUTQ`; `/dev/vsock` local CID ioctl; and namespace sysctl read/write behavior for global and local modes.
