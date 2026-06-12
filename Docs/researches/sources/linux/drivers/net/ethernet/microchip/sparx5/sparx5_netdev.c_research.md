# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_netdev.c

## Purpose
Defines Sparx5 netdev creation, lifecycle, net_device operations, and injection frame header encoding. It is the bridge between Linux network devices and Sparx5 port, phylink, TC, timestamping, and packet transmit paths.

## Important APIs/Data Structures
`sparx5_create_netdev()`, `sparx5_register_netdevs()`, `sparx5_unregister_netdevs()`, `sparx5_destroy_netdevs()`, and `sparx5_netdevice_check()` are the exported local APIs. `sparx5_port_netdev_ops` binds `ndo_open`, `ndo_stop`, `ndo_start_xmit`, stats, MAC address changes, TC setup, and hwtstamp ioctls. IFH helpers include `sparx5_set_port_ifh()`, `sparx5_set_port_ifh_rew_op()`, `sparx5_set_port_ifh_pdu_type()`, `sparx5_set_port_ifh_pdu_w16_offset()`, and `sparx5_set_port_ifh_timestamp()`.

## Control Flow
Opening a port enables queue forwarding, connects phylink to the PHY, starts phylink, and powers up SerDes for non-PHY ports. Stop reverses this sequence and powers SerDes down. Netdev creation allocates an etherdev with `struct sparx5_port` private data, enables hardware TC features, sets netdev and ethtool ops, and derives a per-port MAC. Registering netdevs also initializes each port injection timer.

## Dependencies
Depends on `sparx5_main_regs.h`, `sparx5_main.h`, `sparx5_port.h`, `sparx5_tc.h`, phylink, PHY, ethtool, and kernel hwtstamp APIs. IFH encoding depends on device-specific bit positions and `sparx5_get_pgid()`.

## Integration Points
Transmit calls `sparx5_port_xmit_impl()` in `sparx5_packet.c`. TC setup is delegated to `sparx5_port_setup_tc()`. Timestamp get/set delegates to PTP helpers. Bridge multicast sync interacts with `sparx5_mc_sync()` and `sparx5_mc_unsync()`.

## Risks
IFH field positions differ for Sparx5 versus non-Sparx5 variants, so incorrect `is_sparx5()` handling misroutes frames or corrupts PTP metadata. Error unwinding during open must leave phylink and port enable state consistent. MAC address changes update MACT state using current PVID, so VLAN state matters.

## Test/Build Signals
Build requires the netdev ops signatures to match the kernel version. Runtime checks include successful `register_netdev()`, port open/close, `ip link set address`, `tc` offloads, and `ethtool -T`/hwtstamp configuration when PTP is enabled.
