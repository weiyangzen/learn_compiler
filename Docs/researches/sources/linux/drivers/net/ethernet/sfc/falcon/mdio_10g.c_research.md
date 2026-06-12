# Research: sources/linux/drivers/net/ethernet/sfc/falcon/mdio_10g.c

## Purpose
This source implements shared helper logic for IEEE 802.3 Clause 45 10G MDIO PHYs. It handles PHY ID decoding, MMD reset/probing, link status evaluation, loopback and low-power controls, autonegotiation advertisement, pause resolution, ethtool setting updates, and MDIO liveness testing.

## Important APIs/Data Structures
Exported helpers include `ef4_mdio_id_oui()`, `ef4_mdio_reset_mmd()`, `ef4_mdio_wait_reset_mmds()`, `ef4_mdio_check_mmds()`, `ef4_mdio_links_ok()`, `ef4_mdio_transmit_disable()`, `ef4_mdio_phy_reconfigure()`, `ef4_mdio_set_mmds_lpower()`, `ef4_mdio_set_link_ksettings()`, `ef4_mdio_an_reconfigure()`, `ef4_mdio_get_pause()`, and `ef4_mdio_test_alive()`. The private helper `ef4_mdio_check_mmd()` validates individual MMD responsiveness.

The code operates on `struct ef4_nic`, especially `efx->mdio`, `efx->phy_op`, `efx->phy_mode`, `efx->loopback_mode`, `efx->link_advertising`, `efx->wanted_fc`, and `efx->mac_lock`.

## Control Flow
Reset helpers write `MDIO_CTRL1_RESET` and poll until reset clears or a timeout expires. MMD probing reads device-present registers from a selected probe MMD, verifies all requested MMD bits, then checks STATUS2 for each required MMD except AN. Link checking first short-circuits internal loopbacks and disabled modes, masks out MMDs hidden by selected loopbacks, then delegates to `mdio45_links_ok()`.

Reconfiguration writes transmit-disable and loopback bits to PMA/PMD, PCS, and PHYXS MMDs. Ettool setting changes compare the requested settings against the current PHY settings, reject unsupported non-TP or non-autonegotiated changes, update driver advertising, and restart AN. Liveness testing locks `mac_lock`, reads ID registers from the first present MMD, rejects all-zero/all-ones IDs, and reuses MMD probing.

## Dependencies
This file depends on Linux MDIO, MII, ethtool link settings, delay primitives, and driver definitions from `net_driver.h`, `mdio_10g.h`, and `workarounds.h`. It calls inline MDIO accessors from `mdio_10g.h` and generic helpers such as `mdio45_links_ok()`, `mdio_set_flag()`, `mii_advertise_flowctrl()`, and `mii_resolve_flowctrl_fdx()`.

## Integration Points
PHY drivers such as the QT202x implementation use these helpers through their `struct ef4_phy_operations` methods. Ettool link-setting paths call `ef4_mdio_set_link_ksettings()` and PHY-specific `get_link_ksettings()`. Port reconfiguration uses transmit-disable, loopback, AN, and low-power helpers. Self-test paths use `ef4_mdio_test_alive()`.

## Risks
Timeout constants and sleep intervals assume PHY reset behavior stays within expected bounds. `ef4_mdio_set_link_ksettings()` only supports specific TP/autonegotiated changes and rejects others, which is correct for these PHYs but easy to misapply elsewhere. MMD masks must be accurate; missing an MMD can report false link, while including an absent MMD can block initialization. Pause resolution depends on AN being present when `EF4_FC_AUTO` is requested.

## Test/Build Signals
Build signals include successful linkage of all PHY operations using the shared helpers. Runtime signals include PHY reset completion, MMD present logs, link-up/link-down transitions, loopback tests, ethtool link-setting acceptance/rejection, pause negotiation results, and MDIO self-test results. Failures commonly surface as `-ETIMEDOUT`, `-EIO`, `-ENODEV`, or `-EINVAL`.
