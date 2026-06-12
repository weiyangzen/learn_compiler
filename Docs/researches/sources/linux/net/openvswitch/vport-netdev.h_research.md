# Research: sources/linux/net/openvswitch/vport-netdev.h

## Purpose
`vport-netdev.h` declares helpers for vports backed by Linux `net_device` objects. It is shared by the ordinary netdev backend and tunnel backends that create Linux tunnel devices and then link them into the OVS datapath.

## Important APIs/Data Structures
The header declares `ovs_netdev_get_vport()`, `ovs_netdev_link()`, `ovs_netdev_detach_dev()`, `ovs_netdev_init()`, `ovs_netdev_exit()`, and `ovs_netdev_tunnel_destroy()`.

## Control Flow
Backends create or obtain a `net_device`, assign it to `vport->dev`, and call `ovs_netdev_link()` to attach RX handling, master upper-device relationships, promiscuity, and OVS private flags. On destruction they use either ordinary netdev destroy logic or `ovs_netdev_tunnel_destroy()`.

## Dependencies
The header depends on `linux/netdevice.h`, RCU declarations, and `vport.h`.

## Integration Points
`vport-netdev.c` implements these declarations. GRE, VXLAN, and Geneve vport modules use `ovs_netdev_link()` and `ovs_netdev_tunnel_destroy()`. Internal-device code uses `ovs_is_internal_dev()` to prevent attaching internal devices through the netdev backend.

## Risks
The helper APIs assume callers have initialized `vport->dev` correctly and understand whether the device is tunnel-owned. Passing the wrong `tunnel` flag can either leak created tunnel devices or delete devices not owned by OVS.

## Test/Build Signals
Build signals include tunnel backend symbol resolution. Runtime validation should cover adding/removing external netdev ports, tunnel ports, device unregister notifications, and packet ingress through the registered RX handler.
