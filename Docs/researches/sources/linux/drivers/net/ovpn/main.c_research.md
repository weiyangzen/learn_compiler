# Research: sources/linux/drivers/net/ovpn/main.c

## Purpose
This file registers the OpenVPN data channel offload netdevice and module. It defines ovpn device setup, rtnl link creation attributes, per-device initialization and teardown, carrier behavior for P2P/MP modes, and module registration for rtnl and generic netlink.

## Important APIs/Data Structures
The public API is `ovpn_dev_is_valid`. `ovpn_netdev_ops` provides init, uninit, and start_xmit. `ovpn_link_ops` registers the `ovpn` rtnl link kind. `struct ovpn_priv` is initialized here with device pointer, mode, lock, peer storage, keepalive work, and GRO cells. `ovpn_policy` validates `IFLA_OVPN_MODE`.

## Control Flow
Module init registers rtnl link ops, registers the ovpn generic netlink family, then initializes TCP support. Device setup configures an ARPHRD_NONE point-to-point no-ARP netdevice, features, dst retention, MTU/headroom/tailroom, ethtool ops, and private destructor. Newlink parses P2P/MP mode, initializes private state and keepalive work, sets carrier on for MP and off for P2P, then registers the device. Netdev init creates GRO cells and allocates MP peer hash tables when needed. Uninit disables keepalive work, frees peers, and destroys GRO cells. Module cleanup unregisters netlink/rtnl and waits for RCU callbacks.

## Dependencies
The file depends on rtnl link registration, generic netlink registration from `netlink.h`/generated code, GRO cells, IPv4 device configuration, peer management, TCP/UDP helpers, ethtool, netdevice feature setup, and OpenVPN UAPI attributes.

## Integration Points
Userspace creates ovpn interfaces through rtnetlink and configures peers/keys through generic netlink. `io.c` supplies the TX path. Peer code consumes the MP peer tables allocated here. `ovpn_dev_is_valid` lets netlink and socket paths validate ifindexes.

## Risks
MP mode allocates a large peer container and disables IPv4 redirects, so allocation failure aborts device init after GRO setup. Carrier semantics differ by mode, and P2P peer add/delete must keep carrier state consistent. Device MTU depends on `OVPN_HEAD_ROOM`; protocol overhead changes must update both files.

## Test/Build Signals
Tests should create P2P and MP ovpn devices, inspect rtnl `IFLA_OVPN_MODE`, verify carrier defaults, configure peers/keys through netlink, transmit via `ovpn_net_xmit`, remove devices with active peers/keepalive work, and unload the module with RCU callbacks pending.
