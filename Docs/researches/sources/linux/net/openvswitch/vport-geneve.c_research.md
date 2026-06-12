# Research: sources/linux/net/openvswitch/vport-geneve.c

## Purpose
`vport-geneve.c` implements the Open vSwitch Geneve tunnel vport backend. It creates collect-metadata Geneve netdevices, records the configured destination UDP port, links the device into the OVS datapath, and registers the backend as a loadable vport type.

## Important APIs/Data Structures
`struct geneve_port` stores the userspace-supplied destination port in vport private data. `geneve_get_options()` serializes that destination port to `OVS_TUNNEL_ATTR_DST_PORT`. `geneve_tnl_create()` creates and brings up the Geneve device. `geneve_create()` links it through the shared netdev helper.

`ovs_geneve_vport_ops` uses type `OVS_VPORT_TYPE_GENEVE`, `ovs_netdev_tunnel_destroy()` for teardown, `geneve_get_options()` for option dumps, and `dev_queue_xmit()` for transmit.

## Control Flow
Create requires nested options containing a 16-bit `OVS_TUNNEL_ATTR_DST_PORT`. The backend allocates a vport with private `geneve_port` storage, stores the port, creates a Geneve fallback/collect-metadata device with `geneve_dev_create_fb()`, brings it up, takes a netdevice reference, unlocks RTNL, and then attaches it to OVS with `ovs_netdev_link(vport, true)`.

Module init registers the vport ops; module exit unregisters them. `MODULE_ALIAS("vport-type-5")` supports autoload from `ovs_vport_add()`.

## Dependencies
The file depends on Geneve kernel helpers, rtnetlink/device state via `dev_change_flags()` and `rtnl_delete_link()`, shared OVS vport infrastructure, and `vport-netdev.c` linking/destruction helpers.

## Integration Points
Userspace creates Geneve ports through OVS vport netlink commands. The resulting tunnel device provides tunnel metadata to packet receive, which `vport-netdev.c` forwards into `ovs_vport_receive()`. Netlink key/action handling in `flow_netlink.c` understands Geneve options stored in flow tunnel metadata.

## Risks
Destination port is mandatory; missing or wrong-sized attributes fail creation. Device creation and bring-up run under RTNL and must clean up both netdevices and vports on each error path. Option dumping only reports destination port, so other tunnel behavior comes from collect-metadata device defaults.

## Test/Build Signals
Runtime tests should create and delete Geneve vports, verify mandatory destination-port validation, inspect option dumps, pass encapsulated traffic with Geneve metadata, and unload/reload the module through vport type autoload. Build signals include availability of Geneve helper APIs and exported netdev helpers.
