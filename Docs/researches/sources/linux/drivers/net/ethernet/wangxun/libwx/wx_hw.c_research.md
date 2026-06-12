# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_hw.c

## Purpose

This file provides the shared hardware-control layer for Wangxun libwx Ethernet devices. It handles MDIO access, interrupt masking, flash and firmware host-interface commands, EEPROM reads, MAC/VLAN/multicast filtering, receive/transmit hardware configuration, RSS programming, reset/stop/start sequencing, flow control, SR-IOV/VMDq setup, PCIe MSI-X capability discovery, software initialization, and hardware counter maintenance.

## important APIs/data structures

- MDIO APIs: `wx_phy_read_reg_mdi_c22`, `wx_phy_write_reg_mdi_c22`, `wx_phy_read_reg_mdi_c45`, and `wx_phy_write_reg_mdi_c45`.
- Interrupt APIs: `wx_intr_enable`, internal `wx_intr_disable`, and `wx_irq_disable`.
- Firmware/NVM APIs: `wx_check_flash_load`, `wx_control_hw`, `wx_mng_present`, `wx_host_interface_command`, `wx_set_pps`, `wx_read_ee_hostif`, `wx_read_ee_hostif_buffer`, and `wx_init_eeprom_params`.
- Address/filter APIs: `wx_get_mac_addr`, `wx_init_rx_addrs`, `wx_mac_set_default_filter`, `wx_add_mac_filter`, `wx_del_mac_filter`, `wx_flush_sw_mac_table`, `wx_mta_vector`, `wx_set_mac`, and `wx_set_rx_mode`.
- Queue/configuration APIs: `wx_disable_rx`, `wx_disable_rx_queue`, `wx_enable_rx_queue`, `wx_change_mtu`, `wx_configure_rx`, `wx_configure`, `wx_start_hw`, `wx_stop_adapter`, `wx_reset_mac`, and `wx_reset_misc`.
- RSS/VLAN/flow-control APIs: `wx_rss_indir_tbl_entries`, `wx_store_reta`, `wx_store_rsskey`, `wx_config_rss_field`, `wx_enable_rss`, `wx_set_vfta`, `wx_vlan_rx_add_vid`, `wx_vlan_rx_kill_vid`, and `wx_fc_enable`.
- Initialization/stat APIs: `wx_get_pcie_msix_counts`, `wx_sw_init`, `wx_update_stats`, and `wx_clear_hw_cntrs`.

## control flow

- Hardware startup normally seeds software state with `wx_sw_init`, initializes EEPROM details, resets/starts hardware, then calls `wx_configure` to program packet buffers, virtualization, port TPIDs, receive mode, VLAN restore, FDIR, Tx, Rx, and ISB DMA.
- Firmware commands enter `wx_host_interface_command`, validate length/alignment, then use either the legacy management mailbox path or SW/FW ring path depending on `WX_FLAG_SWFW_RING`.
- Receive filter setup starts from `wx_init_rx_addrs`, uses a software MAC table for RAR synchronization, hashes multicast addresses into the MTA, restores VF multicast state when SR-IOV is active, and drives VLAN promiscuous/filter state from netdev flags and features.
- Queue configuration programs descriptor base addresses, sizes, head/tail pointers, RSC/merge settings, and descriptor thresholds before enabling hardware rings and replenishing RX buffers.
- RSS configuration writes keys, redirection tables, packet-type fields, RSS enable bits, and SR-IOV-specific per-pool registers.
- Stop/reset paths disable RX, mask interrupts, disable queues, clear pending interrupts, disable PCIe bus mastering, and reset MAC/miscellaneous registers.
- Statistics update accumulates per-ring software counters and clear-on-read hardware counters under `wx->hw_stats_lock`.

## Dependencies

- Linux PCI, netdevice, etherdevice, VLAN, PHY/MDIO, and polling helpers.
- Internal register and structure definitions from `wx_type.h`, data-path helpers from `wx_lib.h`, SR-IOV/VF helpers from `wx_sriov.h` and `wx_vf.h`, and exported declarations in `wx_hw.h`.
- Hardware access macros such as `rd32`, `wr32`, `wr32m`, `rd32a`, `wr32a`, `rd64`, `rd32_wrap`, and `WX_WRITE_FLUSH`.
- `struct wx`, `struct wx_ring`, `struct wx_hw_stats`, `struct wx_mac_addr`, `struct wx_eeprom_info`, ring feature arrays, bitmaps, and VF storage are central state holders.

## integration points

- `wx_lib.c` depends on these functions for interrupt enable, RX buffer replenishment after ring programming, RSS enable/configuration, stats, and feature changes.
- `wx_ethtool.c` calls RSS, stats, coalescing, WOL, and reset-adjacent helpers indirectly through this file.
- `wx_ptp.c` calls `wx_set_pps` and relies on PTP register access and MAC type/speed state configured here.
- PF/VF driver probe, open, close, reset, VLAN, multicast, MAC address, and netdev feature paths use this file as the hardware programming backend.

## Risks

- Register ordering matters. Several paths rely on flushes, polling loops, and disabling queues before changing descriptor registers.
- Firmware mailbox access is serialized through semaphores or state bits; missed release paths can block future management commands.
- MAC/VLAN table shadows must stay synchronized with hardware, especially with SR-IOV, VLAN promiscuous mode, and errata-driven shadow maintenance.
- Flow-control thresholds depend on MTU, packet buffer size, and SR-IOV latency; bad values can disable pause behavior or cause XOFF floods.
- `wx_sw_init` allocates RSS key and MAC table resources; failures must unwind consistently in the caller.
- Counter reads are often clear-on-read or wrap-sensitive, so stats code must preserve `last_stats` state and lock ordering.

## test/build signals

- Build signal: this module exports many symbols declared in `wx_hw.h`; compile/link errors quickly reveal signature drift.
- Runtime signal: probe/open should show successful flash load checks, EEPROM reads, MAC address initialization, queue configuration, and interrupt enablement.
- Runtime signal: changing MTU, MAC address, VLANs, multicast lists, RSS settings, pause parameters, and SR-IOV VF spoof checking exercises most control paths.
- Failure signal: poll timeouts on MDIO, flash, security RX path, PCIe transaction pending, or queue enable/disable indicate hardware sequencing problems.
