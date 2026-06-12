# Research: sources/linux/net/openvswitch/vport-vxlan.c

## Purpose
`vport-vxlan.c` implements the Open vSwitch VXLAN tunnel vport backend. It creates collect-metadata VXLAN devices with a userspace-supplied UDP destination port and optional GBP extension support, then links them into the OVS datapath.

## Important APIs/Data Structures
`vxlan_get_options()` serializes destination port and optional `OVS_VXLAN_EXT_GBP` extension flags. `vxlan_configure_exts()` parses extension options into `struct vxlan_config`. `vxlan_tnl_create()` builds the VXLAN device and `vxlan_create()` links it through the netdev helper.

`ovs_vxlan_netdev_vport_ops` uses type `OVS_VPORT_TYPE_VXLAN`, `ovs_netdev_tunnel_destroy()`, `vxlan_get_options()`, and `dev_queue_xmit()`.

## Control Flow
Create requires `OVS_TUNNEL_ATTR_DST_PORT`; it initializes `vxlan_config` with `no_share`, collect metadata, IPv6 zero-checksum receive, and `IP_MAX_MTU`. If extension options are present, nested parsing enables `VXLAN_F_GBP`. It allocates a vport, creates the VXLAN device under RTNL, brings it up, stores and holds the netdevice, and calls `ovs_netdev_link(vport, true)`.

Module init and exit register/unregister the vport ops. `MODULE_ALIAS("vport-type-4")` supports autoload.

## Dependencies
The file depends on VXLAN kernel APIs, RTNL, UDP/IP tunnel helpers, Open vSwitch tunnel option UAPI, common vport infrastructure, and `vport-netdev.c`.

## Integration Points
Userspace vport commands supply VXLAN options. Flow netlink tunnel parsing supports VXLAN metadata, including GBP, in `flow_netlink.c`. Packet ingress and egress go through the shared netdev RX/send paths.

## Risks
Destination port validation is mandatory. Extension parsing rejects malformed nested attributes. The code uses collect metadata and large MTU defaults; behavior assumes flow actions/tunnel metadata choose actual tunnel endpoints. Error handling must delete partially registered devices and free vports in the correct RTNL state.

## Test/Build Signals
Runtime tests should cover VXLAN create/delete, missing or malformed destination port, GBP option parse and dump, VXLAN traffic with metadata, option round trips, module autoload, and failure cleanup. Build signals include VXLAN API availability and `OVS_VXLAN_EXT_MAX` policy consistency.
