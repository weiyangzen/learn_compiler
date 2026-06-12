# Research: sources/linux/net/openvswitch/vport-gre.c

## Purpose
`vport-gre.c` implements the Open vSwitch GRE tunnel vport backend. It creates a fallback GRE tap netdevice, brings it up, attaches it to the OVS datapath through the shared netdev backend, and registers the backend for module autoload.

## Important APIs/Data Structures
The file defines `gre_tnl_create()`, `gre_create()`, and `ovs_gre_vport_ops`. GRE needs no private vport data and no get-options callback in this file.

`ovs_gre_vport_ops` uses type `OVS_VPORT_TYPE_GRE`, `dev_queue_xmit()` for send, and `ovs_netdev_tunnel_destroy()` for teardown.

## Control Flow
Create allocates a vport, takes RTNL, creates a GRE tap fallback device with `gretap_fb_dev_create()`, brings it up, stores and holds the netdevice on the vport, unlocks RTNL, and links the vport using `ovs_netdev_link(vport, true)`.

Module init registers the vport ops and module exit unregisters them. `MODULE_ALIAS("vport-type-3")` lets `request_module()` resolve GRE vport creation.

## Dependencies
The file depends on GRE/IP tunnel helpers, RTNL and netdevice APIs, `datapath.h`, `vport.h`, and shared netdev vport helpers.

## Integration Points
GRE ports enter the common vport registry. Packet ingress uses the RX handler installed by `ovs_netdev_link()`, and egress uses `dev_queue_xmit()`. Tunnel metadata is extracted by generic tunnel/SKB helpers and then represented in `sw_flow_key` by `flow.c`.

## Risks
Error paths must undo partially created devices and allocated vports under RTNL. Since there are no vport options here, GRE behavior is driven by the fallback tunnel device and metadata actions; incompatible expectations from userspace would need validation elsewhere.

## Test/Build Signals
Runtime tests should create/delete GRE vports, verify module autoload alias, send and receive GRE traffic with tunnel metadata, and test device creation failure cleanup. Build signals include availability of `gretap_fb_dev_create()` and shared netdev helper symbols.
