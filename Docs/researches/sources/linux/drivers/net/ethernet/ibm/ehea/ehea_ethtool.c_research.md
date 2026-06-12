# Research: sources/linux/drivers/net/ethernet/ibm/ehea/ehea_ethtool.c

## Purpose

This file implements eHEA's ethtool interface. It exposes link settings, driver identity, message-level control, autonegotiation reset, and driver-specific statistics to standard ethtool users.

## Important APIs/Data Structures

- `ehea_get_link_ksettings` senses current port attributes and translates eHEA speeds/duplex into `struct ethtool_link_ksettings`.
- `ehea_set_link_ksettings` validates requested speed/duplex/autoneg combinations and calls `ehea_set_portspeed`.
- `ehea_nway_reset` restarts autonegotiation by setting `EHEA_SPEED_AUTONEG`.
- `ehea_get_drvinfo`, `ehea_get_msglevel`, and `ehea_set_msglevel` expose driver metadata and netif debug level.
- `ehea_ethtool_stats_keys`, `ehea_get_strings`, `ehea_get_sset_count`, and `ehea_get_ethtool_stats` provide per-port and per-port-resource counters.
- `ehea_set_ethtool_ops` assigns the file's `struct ethtool_ops` to a net device.

## Control Flow

Link queries first call `ehea_sense_port_attr` so ethtool sees current firmware state. Link-setting writes map ethtool speeds to hypervisor speed constants, reject unsupported half-duplex gigabit/10G requests, then apply the change through `ehea_set_portspeed`. Statistics collection zeroes the output array, adds top-level port counters, aggregates error counters across all `EHEA_MAX_PORT_RES` resources, and reports each resource's available send WQEs.

## Dependencies

The file depends on `ehea.h` for port state, speed constants, stats structures, and `DRV_*` metadata. It depends on `ehea_phyp.h` for hypervisor speed constants such as `H_SPEED_10M_F` and `H_SPEED_10G_F`. It also depends on netdev and ethtool helper APIs, including legacy link-mode conversion helpers.

## Integration Points

`ehea_main.c` calls `ehea_set_ethtool_ops` when creating each netdev. The speed and carrier data returned here comes from `ehea_sense_port_attr` and `ehea_set_portspeed`, both implemented in `ehea_main.c`. Statistics are read directly from `struct ehea_port` and `struct ehea_port_res`, which are updated by TX, RX, reset, and polling paths.

## Risks

The stats key list and `ehea_get_ethtool_stats` write order must remain synchronized. Link-mode reporting uses legacy `SUPPORTED_*` and `ADVERTISED_*` bitmaps before converting to modern link modes, so unsupported combinations could be misreported if speed handling changes. The stats loop always reads 16 port resources, matching `EHEA_MAX_PORT_RES`; changing that constant or real queue count requires care.

## Test/Build Signals

Build signals include successful resolution of `ehea_sense_port_attr`, `ehea_set_portspeed`, and ethtool link-ksettings APIs. Runtime signals are sane `ethtool <dev>` speed/duplex/autoneg output, successful or rejected `ethtool -s` operations with expected errno, working `ethtool -S` output with the declared keys, and message-level changes reflected in `port->msg_enable`.
