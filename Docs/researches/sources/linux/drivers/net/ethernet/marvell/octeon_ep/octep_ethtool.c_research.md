# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_ethtool.c

## Purpose

This file exposes Octeon EP driver information, statistics, link settings, and channel counts through ethtool.

## Important APIs and Data Structures

- `octep_set_ethtool_ops()` installs the driver's `struct ethtool_ops` on a netdevice.
- Global, TX-queue, and RX-queue stat string arrays define the `ETH_SS_STATS` layout.
- `octep_get_drvinfo()` reports driver name and PCI bus info.
- `octep_get_strings()` and `octep_get_sset_count()` expose stat names and counts.
- `octep_get_ethtool_stats()` combines software queue counters with firmware interface stats fetched by `octep_ctrl_net_get_if_stats()`.
- `OCTEP_SET_ETHTOOL_LINK_MODES_BITMAP()` converts Octeon link-mode bits into ethtool link mode bitmaps.
- `octep_get_link_ksettings()` fetches firmware link info and reports supported/advertised modes, autoneg, pause, port, speed, and duplex.
- `octep_set_link_ksettings()` validates requested settings, converts ethtool advertising bits into Octeon link-mode bits, and sends updates to firmware.
- `octep_get_channels()` reports max and active combined queue counts.

## Control Flow

EtHTool callbacks are synchronous. Stats read path refreshes firmware interface stats, aggregates all software IQ/OQ counters, writes global stat values, then writes per-queue stat values. Link-get path queries firmware, maps Octeon mode bits to ethtool bitmaps, and reflects carrier status into speed/duplex. Link-set path validates full duplex and advertising subset constraints, converts advertised modes, skips no-op changes, sends updated link info to firmware, and updates cached link info on success.

## Dependencies

The file depends on Linux PCI, netdevice, and ethtool APIs plus `octep_config.h`, `octep_main.h`, and `octep_ctrl_net.h`. It relies on common driver stats arrays, link-mode constants, `struct octep_device`, and firmware control commands.

## Integration Points

The common netdevice setup calls `octep_set_ethtool_ops()`. Userspace ethtool commands call these callbacks. Firmware control is involved for hardware stats and link settings, so this file bridges userspace ethtool state to the control mailbox protocol.

## Risks

`octep_get_sset_count()` bases the string count on active IO rings, but `octep_get_ethtool_stats()` iterates `OCTEP_MAX_QUEUES`; if active rings differ from the max, string/data counts can diverge. Firmware control calls ignore errors in some get paths, so stale cached stats or link info can be reported. Link mode conversion is manually duplicated for get and set paths; adding a mode requires updating both directions. Only full duplex is accepted, and port is always reported as fibre.

## Test and Build Signals

Build signals include successful compilation against current ethtool link mode names. Runtime signals include `ethtool -i`, `ethtool -S`, `ethtool <dev>`, `ethtool -s`, and `ethtool -l` returning coherent data, matching string/stat counts, successful firmware stats refresh, and expected link-mode changes after firmware acknowledgement.
