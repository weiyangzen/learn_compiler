# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_phy.c

## Purpose
This file wires the TXGBE physical link side into Linux phylink, MDIO, GPIO, I2C, SFP, clock, and XPCS services. It is the setup/teardown layer that turns WangXun PCI hardware registers into reusable kernel devices for external copper PHYs or SFP/XPCS based optical links.

## important APIs/data structures
- Public entry points: `txgbe_init_phy()`, `txgbe_remove_phy()`, and `txgbe_link_irq_handler()`.
- Software-node setup: `txgbe_swnodes_register()` fills `struct txgbe_nodes` with GPIO, I2C, SFP, and phylink fwnodes.
- PCS/MDIO path: `txgbe_pcs_read()`, `txgbe_pcs_write()`, `txgbe_mdio_pcs_init()`, and `xpcs_create_pcs_mdiodev()`.
- Phylink callbacks: `txgbe_phylink_mac_select()`, `txgbe_mac_prepare()`, `txgbe_mac_finish()`, `txgbe_mac_link_down()`, and `txgbe_mac_link_up()`.
- Device-backed helpers: `txgbe_gpio_init()`, `txgbe_clock_register()`, `txgbe_i2c_register()`, `txgbe_sfp_register()`, and `txgbe_ext_phy_init()`.

## control flow
`txgbe_init_phy()` branches first by MAC type: Amber Lite hardware delegates to `txgbe_phylink_init_aml()`, SP copper uses `txgbe_ext_phy_init()`, and SP non-copper creates software nodes, XPCS, phylink, GPIO, fixed clock, DesignWare I2C platform device, and SFP platform device. Link IRQs read `TXGBE_CFG_PORT_ST` and notify either the XPCS phylink PCS or the MAC phylink instance. Phylink link-up programs flow control, MAC speed, RX/TX enable bits, PTP cycle counter state, and VF link notification; link-down disables TX and notifies VFs.

## Dependencies
- Linux GPIO, software node/property, clock, I2C, regmap, platform device, MDIO, XPCS, PCI, and phylink APIs.
- WangXun shared library headers for register I/O, PTP, SR-IOV mailbox, PHY MDIO access, and reset/link helpers.
- Local TXGBE register and type definitions from `txgbe_type.h`, `txgbe_phy.h`, `txgbe_hw.h`, and Amber Lite support from `txgbe_aml.h`.

## integration points
- Called by the TXGBE PF driver during device bring-up and removal.
- Exposes a synthetic GPIO controller for SFP pins and a synthetic DesignWare I2C platform device for SFP EEPROM/control.
- Integrates XPCS with phylink for optical/backplane-style links and attaches external C45 PHYs for copper.
- Uses `wx_ping_all_vfs_with_link_status()` to propagate PF link transitions to active VFs.

## Risks
- Resource unwind order is hand-coded and differs between AML, SP copper, and SP SFP paths; missed teardown can leak platform devices, software nodes, clocks, or PCS objects.
- `txgbe_i2c_write()` writes the same register twice, which may be intentional hardware pacing but is not locally explained.
- GPIO direction/output updates require `wx->gpio_lock`; any future direct register access must preserve that serialization.
- Link state updates cross phylink, PTP, MAC registers, and VF notifications, so regressions can surface as timing, SR-IOV, or carrier-state bugs.

## test/build signals
- Build requires the phylink, XPCS, GPIO, I2C, regmap, clock, and WangXun shared library APIs to be available.
- Runtime smoke signals are SFP device creation, MDIO bus registration, phylink creation, successful external PHY discovery on copper, and correct link IRQ carrier transitions.
