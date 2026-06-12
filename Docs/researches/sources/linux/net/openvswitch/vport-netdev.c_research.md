# Research: sources/linux/net/openvswitch/vport-netdev.c

## Purpose
`vport-netdev.c` implements OVS vports backed by Linux netdevices. It attaches rx handlers to existing devices, links them under the datapath local device, manages promiscuity and datapath flags, receives packets into OVS, and provides helpers for tunnel netdev-backed vports.

## Important APIs/Data Structures
- `netdev_port_receive()` maps `skb->dev` to a vport, rejects LRO, clones shared skbs, restores Ethernet header position, and calls `ovs_vport_receive()`.
- `netdev_frame_hook()` is the registered rx handler and consumes non-loopback packets.
- `ovs_netdev_link()` attaches a vport to a netdevice with upper-dev linking, rx handler registration, LRO disable, promiscuity increment, and `IFF_OVS_DATAPATH`.
- `netdev_create()` creates ordinary `OVS_VPORT_TYPE_NETDEV` ports from existing devices.
- `ovs_netdev_detach_dev()` unregisters rx handler, unlinks upper device, decrements promiscuity, and clears datapath flag.
- `netdev_destroy()` and `ovs_netdev_tunnel_destroy()` handle ordinary and tunnel-backed teardown.
- `ovs_netdev_get_vport()` returns the vport from rx handler data when the device is an OVS port.
- `ovs_netdev_init()` and `ovs_netdev_exit()` register/unregister netdev vport ops.

## Control Flow
For a normal netdev port, creation allocates a vport, gets the named device in the datapath namespace, validates it is not loopback/internal/unsupported, and links it. Receive packets enter through the netdevice rx handler, are normalized, and flow into `ovs_vport_receive()`. Destroy detaches if still attached, then defers reference release and vport free through RCU.

## Dependencies
The file depends on netdevice, bridge/VLAN, RTNL, skb, Open vSwitch UAPI, tunnel helpers, and local `datapath.h`, `vport.h`, `vport-internal_dev.h`, and `vport-netdev.h`.

## Integration Points
Tunnel vport modules call `ovs_netdev_link()` after creating kernel tunnel devices and use `ovs_netdev_tunnel_destroy()` for cleanup. Generic vport code calls `netdev_create()` via registered ops. Internal-device detection prevents recursively attaching OVS internal devices as external ports.

## Risks
Attach/detach crosses RTNL, RCU, netdevice reference tracking, and netdevice notifier races. `netdev_destroy()` uses memory barriers paired with `ovs_netdev_detach_dev()` before scheduling RCU free. LRO packets are rejected because OVS cannot safely process them in this path.

## Test/Build Signals
Useful tests add/remove physical or dummy netdev ports, verify rx handler registration and packet ingress, validate rejection of loopback/internal/unsupported devices, exercise tunnel teardown paths, and run with netdevice refcount/debug options to catch detach races.
