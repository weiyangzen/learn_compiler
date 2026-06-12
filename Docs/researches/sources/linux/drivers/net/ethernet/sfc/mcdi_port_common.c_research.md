# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_port_common.c

## Purpose
This file implements the shared firmware-controlled PHY, link, MAC, module EEPROM, self-test, FEC, and MAC statistics operations for SFC devices using MCDI. It is the main translation layer between Linux ethtool/netdev state and MCDI protocol commands.

## Important APIs/Data Structures
- `struct efx_mcdi_phy_data` is filled by `efx_mcdi_get_phy_cfg()` and stores PHY flags, media type, capability masks, port/channel IDs, module names, and forced capability state.
- Link/FEC conversion helpers include `mcdi_to_ethtool_linkset()`, `ethtool_linkset_to_mcdi_cap()`, `ethtool_fec_caps_to_mcdi()`, and `mcdi_fec_caps_to_ethtool()`.
- PHY lifecycle and configuration APIs include `efx_mcdi_phy_probe()`, `efx_mcdi_phy_remove()`, `efx_mcdi_phy_get_link_ksettings()`, `efx_mcdi_phy_set_link_ksettings()`, `efx_mcdi_phy_get_fecparam()`, and `efx_mcdi_phy_set_fecparam()`.
- MAC APIs include `efx_mcdi_set_mac()`, `efx_mcdi_set_mtu()`, `efx_mcdi_mac_init_stats()`, `efx_mcdi_mac_start_stats()`, `efx_mcdi_mac_pull_stats()`, and `efx_mcdi_mac_fini_stats()`.
- Module and diagnostics APIs expose BIST, cable diagnostics, and SFP/QSFP EEPROM data to ethtool.

## Control Flow
PHY probe allocates `efx_mcdi_phy_data`, fetches static PHY configuration, reads current link state, initializes advertising or forced capability state, verifies loopback enum compatibility, reads supported loopback modes, decodes link state, captures initial FEC mode, and establishes default flow control. Link reconfiguration converts saved advertising or forced settings plus FEC and PHY power flags into `MC_CMD_SET_LINK`.

Ettool link setting paths validate requested autoneg, speed, and duplex, map them into MCDI capability bits, send firmware updates, and then update local advertising/forced state only after firmware accepts the change. FEC get/set paths use `MC_CMD_GET_LINK` V2 fields when available and preserve the chosen ethtool FEC mask for later link reconfiguration.

Diagnostics start a firmware BIST, poll up to ten seconds, and populate ethtool result slots, including SFT9001 cable details. Module EEPROM reads identify SFP/QSFP layout, page through `MC_CMD_GET_PHY_MEDIA_INFO`, and tolerate missing optional QSFP pages by zero-filling them. MAC programming sends address, MTU, RXFCS inclusion, and flow-control mode with `MC_CMD_SET_MAC`; stats setup allocates a coherent DMA buffer, enables/pulls/stops firmware DMA statistics, and marks generation words invalid before reads.

## Dependencies
The file depends on `mcdi_port_common.h`, `efx_common.h`, `nic.h`, MCDI RPC helpers, `mcdi_pcol.h` field macros, ethtool link/FEC/module structures, kernel DMA allocation through `efx_nic_alloc_buffer()`, and core SFC link helpers such as `efx_link_status_changed()` and `efx_link_set_wanted_fc()`.

## Integration Points
It backs public declarations in `mcdi_port_common.h` and is called by `mcdi_port.c`, ethtool operations, monitor/link event code, self-test code, and NIC-type callbacks for stats and MAC reconfiguration. Link-change events enter through `efx_mcdi_process_link_change()`, which decodes MCDI event fields and notifies the netdev link layer.

## Risks
The conversion tables must stay aligned with firmware capability bits and Linux ethtool bit names. FEC semantics are explicitly driver-defined for ambiguous ethtool bit combinations, so changes can alter user-visible configuration. Firmware response length checks are critical for V2 fields and EEPROM pages. Stats DMA uses generation words to avoid torn reads; missed invalidation or incorrect `num_mac_stats` could expose stale or inconsistent counters. Several functions assume `efx->phy_data`, `efx->net_dev`, and MCDI transport are valid in their lifecycle phase.

## Test/Build Signals
Build should cover SFC with ethtool, MCDI, and module EEPROM support. Runtime signals include successful port probe, link mode get/set, forced and autoneg configuration, FEC get/set on 25G/50G/100G links, loopback mode reporting, BIST execution, SFP/QSFP EEPROM reads, MTU and flow-control reconfiguration, MAC stats start/pull/stop, and link-change event processing.
