# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_ethtool.c

## Purpose
`hinic_ethtool.c` implements the ethtool operations for HiNIC PF and VF netdevs. It exposes link settings, driver info, ring parameters, interrupt coalescing, pause settings, channels, RSS configuration, statistics, self-tests, LED identification, module EEPROM, and link extended state.

## Important APIs/data structures
The public entry point is `hinic_set_ethtool_ops()`, which installs either `hinic_ethtool_ops` for PFs or `hinicvf_ethtool_ops` for VFs. Internal structures map hardware link modes to ethtool bits, store temporary link settings, and describe stats fields with name/size/offset records. Important arrays include hardware-to-ethtool speed/link maps, function stats, port stats, TX queue stats, RX queue stats, and self-test strings.

## Control flow
Get/set link settings query port capabilities, link state, advertised/supported modes, autoneg, pause support, and then translate to ethtool fields; setting validates autoneg/speed and uses combined or fallback hardware commands. Ringparam changes validate queue depth, round to powers of two, and restart the netdev if running. Coalesce operations convert ethtool microsecond/frame units to hardware units and update all or per-queue interrupt settings. RSS get/set paths read and update hash fields, indirection table, key, and hash engine. Stats paths collect vport, port, and per-queue stats. Self-test disables carrier/TX, optionally enables internal loopback, transmits known packets, verifies RX buffer contents, then restores link handling.

## Dependencies
This file depends on Linux ethtool/netdevice/SFP APIs, HiNIC port and hardware command functions, TX/RX queue stats helpers, netdev open/close paths, RSS firmware operations, interrupt configuration, loopback transmit support, and `struct hinic_dev` state from `hinic_dev.h`.

## Integration points
The main driver calls `hinic_set_ethtool_ops()` after netdev setup. PF ethtool ops include pause, self-test, LED, module EEPROM, and link extended state; VF ops expose a reduced set without those PF-only operations. Many operations call firmware through `hinic_port_*`, `hinic_get_*`, and `hinic_set_*` helpers defined in other HiNIC files.

## Risks
Several operations restart a running netdev, so failures can leave user-visible interface disruption. Coalesce conversion truncates to hardware units and treats zero timer or frame limits as disabling coalescing. RSS state is cached in user buffers and hardware templates; partial failures can desynchronize user shadow state. Loopback self-test manipulates carrier and TX queues and allocates large buffers, so it must not run when the interface is down.

## Test/build signals
Build signals include successful initialization of `struct ethtool_ops` against the current kernel API. Runtime signals include working `ethtool -i`, `-k/-g/-G/-c/-C/-l/-L/-x/-X/-S/-t/-p/-m` style operations where supported, correct PF/VF operation differences, and no netdev restart failures after ring/channel changes.
