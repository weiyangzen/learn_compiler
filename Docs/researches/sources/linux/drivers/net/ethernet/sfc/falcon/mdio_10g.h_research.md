# Research: sources/linux/drivers/net/ethernet/sfc/falcon/mdio_10g.h

## Purpose
This header declares the shared Clause 45 MDIO helper interface for 10G PHY support and provides small inline wrappers around the NIC's MDIO bus methods. It is the public surface used by PHY implementations in the Falcon driver.

## Important APIs/Data Structures
Inline helpers include `ef4_mdio_id_rev()`, `ef4_mdio_id_model()`, `ef4_mdio_read()`, `ef4_mdio_write()`, `ef4_mdio_read_id()`, `ef4_mdio_phyxgxs_lane_sync()`, and `ef4_mdio_set_flag()`. Declared functions include `ef4_mdio_id_oui()`, `ef4_mdio_mmd_name()`, `ef4_mdio_reset_mmd()`, `ef4_mdio_check_mmds()`, `ef4_mdio_links_ok()`, `ef4_mdio_transmit_disable()`, `ef4_mdio_phy_reconfigure()`, `ef4_mdio_set_mmds_lpower()`, `ef4_mdio_set_link_ksettings()`, `ef4_mdio_an_reconfigure()`, `ef4_mdio_get_pause()`, `ef4_mdio_wait_reset_mmds()`, and `ef4_mdio_test_alive()`.

The wrappers rely on `struct ef4_nic`, `struct mdio_if_info`, and `struct ethtool_link_ksettings`.

## Control Flow
The read/write wrappers dispatch through `efx->mdio.mdio_read` and `efx->mdio.mdio_write` using `efx->net_dev` and `efx->mdio.prtad`. `ef4_mdio_read_id()` reads low and high device ID registers and combines them into a 32-bit ID. `ef4_mdio_phyxgxs_lane_sync()` reads PHYXS lane status twice, checks alignment, and logs status when sync is missing. The rest of the declared control flow lives in `mdio_10g.c`.

## Dependencies
The header includes Linux MDIO definitions and `efx.h`. It depends on `struct ef4_nic` exposing `net_dev` and `mdio`, and on MDIO constants such as `MDIO_DEVID1`, `MDIO_DEVID2`, `MDIO_MMD_PHYXS`, and `MDIO_PHYXS_LNSTAT`.

## Integration Points
PHY drivers include this header to access MDIO registers, reset MMDs, check link state, configure loopback, and integrate with ethtool link settings. The inline wrappers centralize addressing so PHY code does not repeat `prtad` and net-device plumbing. `ef4_mdio_set_flag()` also exposes debounced flag updates through the generic MDIO layer.

## Risks
The wrappers assume `efx->mdio` callbacks and `prtad` are initialized before use. Some inline functions store reads in unsigned or `u16` variables, so callers must avoid treating invalid negative MDIO returns as valid register values unless the implementation has already validated the bus. Lane sync reads twice by design; changing that can make status sampling less reliable.

## Test/Build Signals
Compilation verifies that all MDIO constants and driver structures are visible to PHY files. Runtime signals include correct PHY ID logging, lane sync diagnostics, successful MMD reset and probe flows, ethtool link-setting support, and PHY self-test behavior.
