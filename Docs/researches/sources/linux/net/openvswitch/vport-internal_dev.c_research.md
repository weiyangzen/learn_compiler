# Research: sources/linux/net/openvswitch/vport-internal_dev.c

## Purpose
`vport-internal_dev.c` implements Open vSwitch internal ports as Linux Ethernet netdevices. These devices expose datapath ports to the host network stack and feed locally transmitted packets back into OVS processing.

## Important APIs/Data Structures
- `struct internal_dev` stores the owning `struct vport` in netdevice private data.
- `internal_dev_xmit()` sends host-stack transmitted skbs into `ovs_vport_receive()`.
- `internal_dev_open()` and `internal_dev_stop()` start and stop the netdevice queue.
- `internal_dev_getinfo()` reports `"openvswitch"` through ethtool.
- `internal_dev_destructor()` frees the vport after netdevice teardown.
- `do_setup()` configures Ethernet semantics, flags, offload features, random MAC, no-queue behavior, and rtnl link ops.
- `internal_dev_create()` allocates a vport and netdevice, registers it in the datapath namespace, and starts the queue.
- `internal_dev_destroy()` stops the queue and unregisters the netdevice.
- `internal_dev_recv()` delivers packets from OVS to the host stack through `netif_rx()`.
- `ovs_is_internal_dev()`, `ovs_internal_dev_get_vport()`, `ovs_internal_dev_rtnl_link_register()`, and unregister counterpart expose integration helpers.

## Control Flow
Creation allocates a vport, allocates a netdevice with `internal_dev` private storage, binds the vport pointer, registers the device under RTNL, sets promiscuity, and starts the queue. Host transmissions enter `internal_dev_xmit()` and are processed as OVS ingress. Packets sent by OVS to the internal port enter `internal_dev_recv()`, are prepared as host packets, counted, and queued to the network stack.

## Dependencies
The file depends on VLAN, netdevice, etherdevice, ethtool, dst/xfrm/rtnetlink helpers, and local `datapath.h`, `vport-internal_dev.h`, and `vport-netdev.h`.

## Integration Points
Generic vport ops registration exposes `OVS_VPORT_TYPE_INTERNAL`. `vport-netdev.c` calls `ovs_is_internal_dev()` to reject treating an internal port as a normal external netdev. Datapath local port creation uses this implementation for the local interface.

## Risks
The netdevice destructor is responsible for freeing the vport, so ownership differs from netdev-backed external ports. `OVSP_LOCAL` devices set `netns_immutable`, making namespace behavior part of the datapath contract. Receive path must drop and count packets if the device is down.

## Test/Build Signals
Runtime signals include creating the OVS local/internal port, host-stack transmit into datapath, OVS egress to host through `netif_rx()`, queue open/stop behavior, ethtool driver reporting, and clean unregister with vport free.
