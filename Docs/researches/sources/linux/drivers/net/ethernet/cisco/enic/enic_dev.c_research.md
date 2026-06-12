# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_dev.c

## Purpose
This file provides serialized wrappers around vNIC device commands used by the enic driver. It centralizes firmware info, statistics, station address, packet filtering, VLAN updates, notification, hang notification, VLAN rewrite mode, device enable/disable reference counting, interrupt coalescing timer info, and device-command status translation.

## Important APIs/data structures
Important functions include `enic_dev_fw_info`, `enic_dev_stats_dump`, `enic_dev_add_station_addr`, `enic_dev_del_station_addr`, `enic_dev_packet_filter`, `enic_dev_add_addr`, `enic_dev_del_addr`, `enic_dev_notify_unset`, `enic_dev_hang_notify`, `enic_dev_set_ig_vlan_rewrite_mode`, `enic_dev_enable`, `enic_dev_disable`, `enic_dev_intr_coal_timer_info`, `enic_vlan_rx_add_vid`, `enic_vlan_rx_kill_vid`, and `enic_dev_status_to_errno`.

All command wrappers serialize with `enic->devcmd_lock`. Enable/disable uses `enic->enable_count` so nested enables only call firmware on the zero-to-one transition and only disable on the one-to-zero transition.

## Control flow
Each wrapper locks `devcmd_lock`, calls the matching `vnic_dev_*` or VLAN helper, unlocks, and returns the result. Station address add/delete first validate `netdev->dev_addr`. VLAN add/kill are called under RTNL by netdev VLAN operations and then lock the device-command path. `enic_dev_status_to_errno` maps firmware `ERR_*` statuses to Linux errno values, defaulting unknown positive status to `-1`.

## Dependencies
This file depends on Linux PCI and etherdevice headers, `vnic_dev.h`, `vnic_vic.h`, `enic_res.h`, `enic.h`, and `enic_dev.h`. It also depends on lower-level VLAN helpers `enic_add_vlan` and `enic_del_vlan` from the enic resource layer in the same driver build.

## Integration points
`enic_main.c` uses these wrappers during probe, open/stop, reset, MAC address changes, multicast filter updates, VLAN netdev operations, and notification setup. `enic_ethtool.c` uses firmware-info and stats wrappers. `enic_pp.c` uses status translation for port-profile commands.

## Risks
The shared `devcmd_lock` is a serialization boundary for many firmware calls; bypassing it can race device commands. `enable_count` must remain balanced across open/reset/error paths. Status translation must track firmware error codes or callers may receive ambiguous `-1`. VLAN add/kill ignore the `proto` argument, so this path assumes CTAG behavior as wired by netdev features.

## Test/build signals
Build signals are successful linkage with vNIC device-command and resource helpers. Runtime signals include ethtool firmware/stats retrieval, address filter updates, VLAN add/delete success, balanced enable/disable transitions, and meaningful errno values on firmware failures.
