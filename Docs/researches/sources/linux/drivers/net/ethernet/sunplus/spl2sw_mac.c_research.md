# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_mac.c

## Purpose
This file programs the Sunplus switch/MAC hardware: port enable/disable, descriptor base addresses, flow thresholds, VLAN membership, CPU-port behavior, MAC address table operations, receive filtering, and software reset.

## Important APIs/Data Structures
Public functions include `spl2sw_mac_hw_start()`, `spl2sw_mac_hw_stop()`, `spl2sw_mac_addr_add()`, `spl2sw_mac_addr_del()`, `spl2sw_mac_hw_init()`, `spl2sw_mac_rx_mode_set()`, `spl2sw_mac_init()`, and `spl2sw_mac_soft_reset()`. It uses `struct spl2sw_common` for MMIO and descriptor DMA state and `struct spl2sw_mac` for port-specific VLAN/MAC state.

## Control Flow
Initialization resets RX cursors and calls `spl2sw_mac_hw_init()`, which disables CPU ports, writes descriptor base addresses, configures flow-control thresholds, LED polarity, CPU learning/forwarding, LAN port controls, forced RMII mode, PVID/VLAN groups, global switch rules, and default interrupt masks. Open/stop paths call hardware start/stop to enable CPU and LAN ports based on `comm->enable`. Address add/delete writes address halves, issues a table command, and polls for completion. Soft reset stops hardware, flushes RX descriptors, resets cursors, reinitializes hardware, and restarts enabled ports.

## Dependencies
It depends on MMIO accessors, `read_poll_timeout()`, bitfield helpers, descriptor helpers, and Sunplus register/field macros.

## Integration Points
Called by probe, open/stop, MAC address changes, RX mode changes, TX timeout recovery, and remove. Descriptor base programming must match the memory layout produced by `spl2sw_desc.c`.

## Risks
Hardware values are mostly fixed magic constants and port assumptions. Forced RMII mode and external PHY address reset to 31 must match MDIO/PHY behavior. Incorrect `comm->enable` updates can disable the wrong LAN port or leave interrupts active.

## Test/Build Signals
Runtime signals include successful hardware init, port enable/disable on `ip link set`, MAC address table add/delete, multicast/promiscuous filter behavior, and recovery after TX timeout.
