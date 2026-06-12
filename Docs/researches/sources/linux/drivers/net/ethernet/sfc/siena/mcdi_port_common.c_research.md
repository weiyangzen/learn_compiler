# Research: sources/linux/drivers/net/ethernet/sfc/siena/mcdi_port_common.c

## Purpose
`mcdi_port_common.c` implements shared MCDI PHY, link, FEC, module EEPROM, MAC configuration, MAC statistics, self-test, and link-event handling for the Siena driver. It translates between Linux/ethtool representations and firmware MCDI protocol fields.

## Important APIs/Data Structures
- `struct efx_mcdi_phy_data` stores firmware PHY configuration: flags, type, capabilities, channel/port, media, MMD mask, revision, and forced link capability.
- PHY lifecycle/API functions include `efx_siena_mcdi_phy_probe()`, `efx_siena_mcdi_phy_remove()`, `efx_siena_mcdi_phy_poll()`, `efx_siena_mcdi_port_reconfigure()`, and `efx_siena_mcdi_phy_test_alive()`.
- Ettool operations include `efx_siena_mcdi_phy_get_link_ksettings()`, `efx_siena_mcdi_phy_set_link_ksettings()`, `efx_siena_mcdi_phy_get_fecparam()`, `efx_siena_mcdi_phy_set_fecparam()`, `efx_siena_mcdi_phy_get_module_info()`, and `efx_siena_mcdi_phy_get_module_eeprom()`.
- MAC operations include `efx_siena_mcdi_set_mac()`, `efx_siena_mcdi_mac_init_stats()`, `efx_siena_mcdi_mac_fini_stats()`, `efx_siena_mcdi_mac_start_stats()`, `efx_siena_mcdi_mac_stop_stats()`, `efx_siena_mcdi_mac_pull_stats()`, and `efx_siena_mcdi_process_link_change()`.
- Conversion helpers map MCDI link capabilities and FEC bits to ethtool link mode masks and `ETHTOOL_FEC_*` bits.

## Control Flow
PHY probe allocates `efx_mcdi_phy_data`, fetches `MC_CMD_GET_PHY_CFG`, reads `MC_CMD_GET_LINK`, updates `efx->phy_data`, MDIO bus fields, advertised or forced capabilities, loopback modes, initial `efx->link_state`, initial FEC config, and desired flow control. On any failure it frees the partially allocated PHY data.

Link reconfiguration computes MCDI capabilities from advertised modes or forced caps, ORs in FEC bits, derives PHY mode flags, and sends `MC_CMD_SET_LINK`. Ettool setters update saved advertising or forced caps only after firmware accepts the change.

Module EEPROM reads determine SFP/QSFP page layout, read 128-byte pages via `MC_CMD_GET_PHY_MEDIA_INFO`, handle SFF-8079/SFF-8472/SFF-8436 differences, and optionally zero-fill missing QSFP upper pages.

MAC configuration sends `MC_CMD_SET_MAC` with device address, MTU, simple unicast reject flag, RX FCS include flag, and flow-control mode. Stats setup allocates a coherent DMA buffer; start/pull/stop issue `MC_CMD_MAC_STATS` with DMA address, period, clear, and enable flags. Link-change events decode speed/flags/flow control and notify the core.

## Dependencies
- Includes `mcdi_port_common.h`, `efx_common.h`, and `nic.h`.
- Depends on `efx_siena_mcdi_rpc()` and quiet/error-reporting MCDI helpers.
- Uses `efx_siena_alloc_buffer()` and `efx_siena_free_buffer()` from NIC common code for stats DMA memory.
- Uses ethtool link mode, FEC, EEPROM, module-info, and test APIs.
- Uses MCDI protocol constants from `mcdi_pcol.h`.

## Integration Points
- Called by `mcdi_port.c` during port probe/remove.
- Port reconfiguration and MAC reconfiguration hooks use the public functions in this file.
- Ettool link settings, FEC, module EEPROM, and self-test operations flow through this layer.
- Link-change event processing updates `efx->link_state` and calls the driver link-status notification path.
- Stats DMA buffer contents are consumed by the NIC type stats update paths.

## Risks
- Capability conversion is lossy: multiple ethtool link-mode bits collapse into one MCDI speed capability, and FEC semantics are explicitly driver-defined.
- `efx_siena_mcdi_phy_get_fecparam()` requires V2 `GET_LINK` output; older firmware returns `-EOPNOTSUPP`.
- EEPROM page probing depends on module type and diagnostic bytes; unsupported address-change modules are deliberately downgraded.
- Stats pull waits for a firmware generation sentinel with a bounded busy wait; stale stats are possible if firmware does not update in time.
- Forced flow-control warnings depend on link partner advertised bits and may not catch every unsupported configuration.

## Test/Build Signals
- Numerous `BUILD_BUG_ON()` checks validate MCDI buffer lengths and loopback enum equivalence.
- Self-test signals come from PHY BIST and optional SFT9001 cable diagnostics.
- Runtime validation includes successful ethtool link/FEC/module queries, successful MAC reconfigure after MTU/address/flow-control changes, non-stale MAC stats, and correct link-change notifications.
