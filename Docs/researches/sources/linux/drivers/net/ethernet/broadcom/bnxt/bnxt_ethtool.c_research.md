# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.c

## Purpose

`bnxt_ethtool.c` implements the `bnxt` driver's ethtool surface. It translates ethtool requests into driver state changes, HWRM firmware commands, ring/resource reconfiguration, RSS/filter programming, firmware and NVM updates, link/FEC/pause/EEE settings, module EEPROM access, diagnostics, register/core dumps, hardware timestamp capabilities, and standardized MAC/RMON/PTP statistics.

## Important APIs/Data Structures

- `bnxt_ethtool_ops` is the exported callback table installed on the netdevice.
- Coalescing callbacks manipulate `struct bnxt_coal` and completion timer-reset flags.
- Statistics use string tables and offset tables for ring RX/TX hardware stats, software ring stats, driver totals, port stats, extended port stats, priority-to-COS stats, RMON histograms, and PTP stats.
- Ring/channel callbacks update RX/TX ring sizes, HDS/tcp-data-split settings, shared-vs-split ring mode, XDP TX rings, RSS table sizes, and ring reservations.
- RX classification uses `struct ethtool_rxnfc`, `struct ethtool_rx_flow_spec`, `struct bnxt_l2_filter`, `struct bnxt_ntuple_filter`, `flow_keys`, and filter hash tables under RCU.
- RSS callbacks use `struct ethtool_rxfh_param`, `struct ethtool_rxfh_context`, `struct bnxt_rss_ctx`, and `struct bnxt_vnic_info`.
- Link mode code maps firmware media, speed, signal mode, FEC, pause, lanes, and autoneg fields into ethtool link mode bitmaps.
- NVM and firmware code uses `bnxt_nvm_defs.h`, `bnxt_fw_hdr.h`, HWRM NVM commands, `request_firmware()`, CRC validation, and package update install/modify flows.
- Diagnostics include firmware self-tests, MAC/PHY/external loopback, IRQ tests, firmware reset, LED identify, register dump, PCIe stats, and coredump callbacks.

## Control Flow

Simple getters read driver state into ethtool structures: message level, coalescing, ring parameters, channels, drvinfo, WoL, link, FEC, pause, EEE, tunables, module information, timestamp info, and statistics. Setters validate capabilities and requested values, update driver state, then either issue targeted HWRM commands or close/reopen the NIC when resources or hardware programming require a reset.

RSS flow has separate paths for global RSS and per-context RSS. Context creation validates support and interface state, allocates VNIC RSS tables, initializes default indirection/key data, allocates and configures a firmware VNIC, and stores the context index. Modification updates keys/indir tables and reprograms VNIC RSS. Removal deletes the context through shared RSS cleanup.

RX classification flow lists rules from L2 and ntuple hash tables, converts stored driver filters back to ethtool flow specs, inserts only supported Ethernet/IP/TCP/UDP/ICMP flows, rejects unsupported masks/VF targets, and deletes rules by software id. Insertions allocate local filter objects, validate duplicates under RCU, then allocate firmware filters.

Link flow maps firmware speed/media/signaling combinations to ethtool link modes for reporting. Setting link ksettings either updates autoneg advertised speeds or forces a supported speed/lane combination, then applies it with `bnxt_hwrm_set_link_setting()` if the interface is running. FEC, pause, and EEE use similar capability checks followed by HWRM link programming.

Firmware/NVM flow distinguishes package installs from direct region flashes. Direct firmware images validate headers/trailers and CRCs before `bnxt_flash_nvram()`. Package installs resize the update directory if needed, stream firmware data through `HWRM_NVM_MODIFY`, call `HWRM_NVM_INSTALL_UPDATE`, handle defrag/no-space/anti-rollback errors, and map firmware install results to user-visible errno and extack messages. EEPROM operations expose NVM directory and item reads, while writes are restricted to PFs and non-executable item types.

Self-test flow queries firmware-supported tests at init, combines them with driver loopback/IRQ tests, rejects unsafe offline tests with active VFs/shared PF/RoCE, optionally half-opens the NIC, runs firmware tests, MAC loopback, PHY loopback, external loopback, IRQ tests, and restores the NIC.

## Dependencies

This file depends heavily on Linux ethtool APIs, netlink extack, PCI, firmware loading, CRC32, PTP timestamp reporting, netdevice queue helpers, linkmode helpers, and module EEPROM constants. Local dependencies include `bnxt.h`, `bnxt_hwrm.h`, `bnxt_xdp.h`, `bnxt_ptp.h`, `bnxt_ethtool.h`, `bnxt_gso.h`, `bnxt_nvm_defs.h`, `bnxt_fw_hdr.h`, and `bnxt_coredump.h`.

## Integration Points

The netdevice ethtool entry point is `bnxt_ethtool_ops`. HWRM integration is pervasive through `hwrm_req_init()`, `hwrm_req_send()`, held responses, and DMA slices. NIC lifecycle functions such as `bnxt_close_nic()`, `bnxt_open_nic()`, `bnxt_half_open_nic()`, `bnxt_reserve_rings()`, and `netdev_update_features()` are used when ethtool changes affect resources. PTP data feeds timestamp info/stats. XDP affects HDS and combined channel restrictions. RDMA auxiliary device state blocks offline tests. NVM helpers declared in the header can be reused by other driver files.

## Risks

The file spans many firmware and netdevice contracts, so capability checks are critical. Several operations close/reopen the NIC and can disrupt traffic. Firmware/package flashing has high blast radius and depends on exact binary validation, update-area sizing, defrag behavior, and admin permissions. RSS table resizing must coordinate global and per-context ethtool state. RX filter insertion relies on mask validation, RCU lookup, firmware allocation, and cleanup on partial failure. Link mode mapping is large and easy to desynchronize from firmware HSI speed/media definitions. Self-tests manipulate loopback and link settings and must restore hardware state after errors.

## Test/Build Signals

Build signals include successful compilation with modern ethtool netlink, PTP, XDP, coredump, firmware, and HWRM definitions. Runtime signals include `ethtool -S`, `-c/-C`, `-g/-G`, `-l/-L`, `-x/-X`, RSS context netlink operations, ntuple rule add/list/delete, `ethtool -i/-d`, WoL toggles, link speed/autoneg/FEC/pause/EEE changes, NVM read/write, package flashing with extack errors, module EEPROM page reads/writes, LED identify, online/offline self-tests, firmware resets, dumps, and timestamp statistics. Negative tests should cover VF restrictions, unsupported firmware capabilities, insufficient TX ring size for SW USO, active VF/RDMA blockers, invalid flow masks, and bad firmware images.
