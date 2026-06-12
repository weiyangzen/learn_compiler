# Research: sources/linux/include/linux/of_net.h

## Purpose
Declares Device Tree network property helpers for MAC addresses, PHY modes, and packet timestamping roles.

## Important APIs/data structures
APIs include `of_get_phy_mode`, `of_get_mac_address`, `of_get_ethdev_address`, `of_get_mac_address_nvmem`, and `of_get_phy_ts_info`. Return values include errno-style failures for missing or invalid properties.

## Control flow
Network drivers decode interface mode strings, fetch MAC addresses from DT or NVMEM, optionally apply them to an Ethernet device, and discover PHY timestamping information from associated nodes.

## Dependencies
Depends on OF node types, netdevice structures, NVMEM-backed MAC lookup paths, and PHY interface definitions.

## Integration points
Integrates DT Ethernet bindings with netdev initialization, PHYLIB mode selection, and timestamping support.

## Risks
MAC address sources may be absent, all-zero, multicast, or inconsistent with NVMEM. Drivers must preserve existing valid addresses when helper lookup fails.

## Test/build signals
Build signals are net drivers compiling with helper prototypes. Runtime signals include stable interface modes, valid netdev MAC addresses, and timestamping capabilities detected from DT.
