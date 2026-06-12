# Research: sources/linux/drivers/net/ethernet/sfc/falcon/tenxpress.c

## Purpose
Implements Falcon support for the SFX7101/TenXpress 10GBASE-T PHY, including probe/init, MDIO configuration, loopback and low-power reconfiguration, link polling, LED control, PHY BIST, and ethtool link settings.

## Important APIs/data structures
- `struct tenxpress_phy_data` tracks the last loopback mode, PHY mode, and repeated bad-link-partner detections.
- `tenxpress_phy_probe()`, `tenxpress_phy_init()`, `tenxpress_phy_reconfigure()`, `tenxpress_phy_poll()`, `sfx7101_phy_fini()`, and `tenxpress_phy_remove()` implement the PHY operation lifecycle.
- `tenxpress_special_reset()` performs a special software reset while stopping Falcon NIC stats because the reset can glitch the XGMAC clock.
- `tenxpress_set_id_led()` provides externally visible LED override control.
- `falcon_sfx7101_phy_ops` exports the operation table to the Falcon driver.

## Control flow
Probe allocates private PHY state, declares required Clause 45 MMDs, enables loopback modes, and advertises 10GBASE-T autoneg support. Initialization lets board code initialize the PHY, waits for required MMDs unless in special mode, programs clock and LED defaults, restores flow-control/autoneg settings, waits briefly, and resets XAUI.

Reconfiguration is skipped for off/special modes. Otherwise it detects transitions back to normal mode and loopback changes that require a special reset plus XAUI reset. It then applies low-power state, TX disable state, generic MDIO PHY reconfiguration, external loopback bit programming, and autoneg reconfiguration. Polling reads PMA/PMD, PCS, and PHYXS link state, forces 10G full-duplex link metadata, gets pause state, and checks whether the link partner appears non-10G-capable.

Offline PHY tests use the fact that BIST runs after special software reset, then restart autoneg. Fini powers down the LNPGA and waits before board power removal.

## Dependencies
- MDIO helpers from `mdio_10g.h` and driver PHY/NIC helpers from `efx.h`, `nic.h`, `phy.h`, and `workarounds.h`.
- Falcon board operations via `falcon_board(efx)->type->init_phy()`.
- Link and flow-control helpers such as `ef4_link_set_wanted_fc()`, `ef4_mdio_an_reconfigure()`, `ef4_mdio_get_pause()`, and `ef4_link_state_equal()`.
- Register constants are local to this file and target SFX7101-specific PMA/PMD, PCS, PHYXS, AN, LED, and GPHY registers.

## Integration points
- The exported `falcon_sfx7101_phy_ops` is consumed by the NIC/board selection layer.
- Self-test code invokes `.test_alive`, `.test_name`, and `.run_tests`.
- Ettool link settings use `.get_link_ksettings`, `.set_link_ksettings`, and `.set_npage_adv`.
- LED identification control is available through `tenxpress_set_id_led()`.

## Risks
- Special reset affects the XGMAC clock; stats are explicitly stopped and restarted to avoid failed stats reads.
- Autoneg link-partner status is racy, so `MAX_BAD_LP_TRIES` debounces before flashing the RX LED and logging an error.
- The PHY supports 10GBASE-T only in this driver configuration; unsupported link partners result in no link.
- Reconfiguration must avoid unnecessary resets because reset churn can glitch link state.

## Test/build signals
- BIST result is reported as the single `"bist"` PHY extended test when offline tests are requested.
- Runtime link-poll changes are visible through `efx->link_state` and link logs.
- Build coverage depends on MDIO and ethtool link-ksettings APIs plus Falcon-specific operation definitions.
