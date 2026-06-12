# Research: sources/linux/net/openvswitch/vport.h

## Purpose
`vport.h` defines the Open vSwitch virtual port abstraction. Vports represent datapath ports backed by internal devices, existing net devices, or tunnel net devices, and provide common APIs for creation, deletion, stats, upcall target selection, packet receive, and packet send.

## Important APIs/Data Structures
`struct vport` stores the backing `net_device`, datapath pointer, upcall port IDs, datapath port number, hash nodes, vport ops, per-CPU upcall stats, detach list, and RCU head.

`struct vport_ops` defines backend methods: create, destroy, optional set/get options, send, module owner, and type. `struct vport_parms` carries netlink-derived create parameters. `struct vport_portids` stores RCU-protected userspace upcall port IDs and reciprocal division state.

Public APIs include vport subsystem init/exit, add/delete/locate, stats and option access, upcall port ID set/get/select, `ovs_vport_receive()`, `ovs_vport_send()`, backend allocation/free, and ops register/unregister.

## Control Flow
Datapath control code builds `vport_parms`, calls `ovs_vport_add()`, and the selected backend creates a `vport`. On ingress, backends call `ovs_vport_receive()` with an SKB and optional tunnel info. On egress, datapath action execution calls `ovs_vport_send()` which checks device type and MTU before invoking the backend send callback.

## Dependencies
The header depends on Linux netdevice, SKB, netlink, RCU, reciprocal division, per-CPU stats, Open vSwitch UAPI, and `datapath.h`.

## Integration Points
`vport.c` implements common behavior. `vport-netdev.c`, `vport-internal_dev.c`, `vport-gre.c`, `vport-vxlan.c`, and `vport-geneve.c` provide backend `vport_ops`. `flow.c` receives the input vport through `OVS_CB(skb)->input_vport`. Datapath upcall code uses upcall port IDs and stats.

## Risks
The abstraction is RCU-heavy: vport lookup and receive happen under RCU while creation/deletion is serialized by OVS locking and sometimes RTNL. Upcall port IDs must not exceed CPU count and must be selected consistently under RCU. Backend private data layout depends on `VPORT_ALIGN` and `vport_priv()`.

## Test/Build Signals
Build signals include backend ops signatures and exported symbol users. Runtime tests should cover port create/delete, module autoload by vport type, netdevice and tunnel backends, upcall PID selection across multiple IDs, stats reporting, MTU drops, and packet receive/send paths.
