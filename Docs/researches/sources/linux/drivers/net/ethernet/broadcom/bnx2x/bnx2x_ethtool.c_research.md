# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_ethtool.c

## Purpose

This file implements the `ethtool_ops` surface for the `bnx2x` driver. It handles link settings, register and firmware dump access, driver information, Wake-on-LAN, debug message level, EEPROM/NVRAM and module EEPROM access, coalescing, ring sizes, pause parameters, EEE, self-tests, statistics, RSS hash configuration, RSS indirection, channel count changes, physical LED identify, timestamp capabilities, and separate PF/VF ethtool operation sets.

## Important APIs/Data Structures

- `bnx2x_ethtool_ops` is the PF ethtool operation table. It includes dump, EEPROM, self-test, EEE, channel, RSS, pause, ring, coalescing, stats, and link setting callbacks.
- `bnx2x_vf_ethtool_ops` is the VF-limited operation table. It omits privileged PF-only operations such as register dumps, EEPROM access, WOL, self-tests, module EEPROM, and EEE.
- `bnx2x_set_ethtool_ops` selects PF or VF operation table based on `IS_PF(bp)`.
- `bnx2x_q_stats_arr` and `bnx2x_stats_arr` describe queue and port/global stats by structure offset, width, visibility, and exported string.
- Register-dump helpers consume `struct dump_header`, `struct reg_addr`, `struct wreg_addr`, and tables from `bnx2x_dump.h`.
- NVRAM helpers include `bnx2x_acquire_nvram_lock`, `bnx2x_release_nvram_lock`, `bnx2x_enable_nvram_access`, `bnx2x_disable_nvram_access`, `bnx2x_nvram_read`, `bnx2x_nvram_read32`, and `bnx2x_nvram_write`.
- Self-test helpers include register, memory, loopback, NVRAM CRC, interrupt, and link tests. Test names are exported through `bnx2x_tests_str_arr`.
- RSS helpers implement ethtool RXFH field selection, indirection table get/set, and ring count/channel management.

## Control Flow

- Link queries use `bnx2x_get_link_ksettings` for PFs and `bnx2x_get_vf_link_ksettings` for VFs. PF mode combines supported media from dual-phy boards, reports current link state, partner advertisements, port type, PHY address, and autoneg state.
- Link changes in `bnx2x_set_link_ksettings` validate MF restrictions, port-type switching, autoneg advertisements, forced speed/duplex combinations, and multi-phy selection. If the interface is running, the driver stops stats, forces a link reset, and reapplies link settings.
- Register dumps are sized from `dump_num_registers`, filtered by chip and preset, and read from idle, regular, CAM/windowed, and paged-register tables. The driver writes a `dump_header`, disables parity attentions during reads, and re-enables parity afterward.
- NVRAM reads validate alignment, bounds, accessibility, and lock acquisition, then issue MCP NVM commands with first/last flags. Writes handle single-byte read-modify-write for ethtool, page-boundary lock release, and legacy byte-order behavior for dword writes.
- Module EEPROM access reads SFP A0 and A2 pages under the PHY lock and reports either SFF-8079 or SFF-8472 based on module capability and diagnostics fields.
- Coalescing, rings, pause parameters, WOL, EEE, and message level callbacks mostly validate capability/state, update fields in `struct bnx2x`, and trigger live hardware reconfiguration when the interface is up.
- Self-test first runs NVRAM CRC checks, then, if the interface is up and offline tests are requested outside MF mode, reloads the NIC in diagnostic mode, runs register/memory/internal loopback and optional external loopback tests, reloads normal mode, then runs interrupt and link tests.
- Stats export first emits per-queue stats for multi-queue configurations and then global/port stats, hiding port stats for VFs.
- RSS field setters validate supported hash tuples by flow type, reject unsupported UDP 4-tuple on E1x chips, and reconfigure RSS live when needed. RXFH indirection maps between ethtool ring indexes and firmware client IDs.
- Channel changes reject SR-IOV-enabled devices, reject separate RX/TX/other channels, update queue counts and interrupt mode, and reload the NIC if running.

## Dependencies

- Kernel ethtool, netdevice, scheduler, CRC32, PCI, DMA, SKB, capability, timestamping, and module EEPROM APIs.
- Driver headers `bnx2x.h`, `bnx2x_cmn.h`, `bnx2x_dump.h`, and `bnx2x_init.h`.
- Hardware access and synchronization helpers: `REG_RD`, `REG_WR`, `DOORBELL_RELAXED`, hardware locks, PHY locks, NVRAM MCP registers, DMA mapping, queue producer/consumer rings, and status blocks.
- Link helpers such as `bnx2x_link_set`, `bnx2x_force_link_reset`, `bnx2x_phy_init`, `bnx2x_link_reset`, `bnx2x_read_sfp_module_eeprom`, `bnx2x_set_led`, and `bnx2x_calc_fc_adv`.
- Slowpath/load helpers such as `bnx2x_nic_unload`, `bnx2x_nic_load`, `bnx2x_reload_if_running`, `bnx2x_queue_state_change`, `bnx2x_rss`, `bnx2x_config_rss_eth`, and interrupt mode setup.

## Integration Points

- User integration is through ethtool commands and netlink ethtool operations attached to `netdev->ethtool_ops`.
- PF operations integrate deeply with firmware/shared memory for version reporting, NVRAM access, EEE status, link capabilities, and dump metadata.
- VF operations expose only safe virtual-function state, using VF link report flags and hiding PF-only register, EEPROM, WOL, and self-test hooks.
- Diagnostic dumps integrate with `bnx2x_dump.h`; self-tests integrate with NIC unload/load modes, queue state ramrods, loopback modes, and NVRAM image CRC tables.
- RSS and channel operations integrate with the driver's queue count, firmware client IDs, MSI-X mode, NAPI objects, and RSS configuration object.
- Timestamp reporting integrates with PTP support when `bp->flags & PTP_SUPPORTED` and `bp->ptp_clock` are present.

## Risks

- Register dumps deliberately touch many hardware addresses and can trigger GRC timeouts; parity attentions must always be restored after dump paths.
- NVRAM locking order is important: per-PF hardware lock is acquired before the per-port MCP arbitration lock to avoid cross-PF corruption. Early returns during page-boundary write lock cycling must not leak enabled access or locks.
- EEPROM writes have special magic values for PHY firmware upgrade flows; incorrect use can reset links, toggle GPIOs, or write flash.
- Link setting changes are constrained by MF mode, media type, port selection, firmware capabilities, and advertised speed masks; incomplete validation can leave inconsistent link parameters.
- Offline self-tests unload and reload the NIC and manipulate TX port input enable registers. Failures must restore normal mode and saved register state.
- RSS indirection uses firmware client IDs internally but ethtool ring indexes externally; off-by-one or base-client mistakes would misroute traffic.
- Channel changes interact with SR-IOV, MSI-X vector allocation, and live NIC reload. They are rejected when VFs exist to avoid disrupting virtual functions.

## Test/Build Signals

- Build signal: the file must compile against the current kernel ethtool API, including `kernel_ethtool_coalesce`, `kernel_ethtool_ringparam`, `ethtool_rxfh_param`, `ethtool_rxfh_fields`, and `kernel_ethtool_ts_info`.
- PF/VF signal: `bnx2x_set_ethtool_ops` should attach full PF ops to PF devices and limited VF ops to VF devices; VF stats should hide port-only counters.
- Dump signal: `ethtool -d`/dump-data requests should return a header with `BNX2X_DUMP_VERSION`, valid chip/path metadata, and lengths matching the selected preset.
- NVRAM signal: aligned reads/writes within `flash_size`, single-byte writes, page-boundary writes, and inaccessible-device cases should return expected status and release locks.
- Link signal: valid autoneg and forced-speed changes should update link parameters and reset link when running; unsupported media/speed/duplex combinations should return `-EINVAL`.
- Self-test signal: online tests should cover NVRAM, interrupt, and link; offline tests should add register, memory, and loopback coverage when not in MF mode.
- RSS/channel signal: supported RXH field settings, UDP 4-tuple restrictions, RXFH indirection, and channel count changes should update hardware only when the device is open and should reject SR-IOV-conflicting changes.
