# Research: sources/linux/drivers/net/phy/adin.c

## Purpose

This file implements the Analog Devices ADIN1200 and ADIN1300 copper Ethernet PHY driver. It handles interface-mode configuration, MDIX, interrupts, ethtool tunables, statistics, Clause 45 register emulation over Clause 22, suspend/resume, and cable diagnostics.

## Important APIs/Data Structures

- `adin_driver[]` registers ADIN1200 and ADIN1300 with `module_phy_driver`.
- `struct adin_priv` stores accumulated hardware statistics from `adin_hw_stats`.
- `struct adin_cfg_reg_map` translates device-property values such as RGMII delays and RMII FIFO depth into register encodings.
- `struct adin_clause45_mmd_map` maps selected Clause 45 MMD registers to ADIN extended Clause 22 register addresses.
- Ettool callbacks include `get_tunable`, `set_tunable`, `get_sset_count`, `get_strings`, `get_stats`, `cable_test_start`, and `cable_test_get_status`.

## Control Flow

Probe allocates `struct adin_priv`. `adin_config_init()` configures RGMII/RMII mode, default downshift, EDPD, clock output, and optional low common-mode impedance. Autonegotiation clears diagnostic clocking, enables linking, applies MDIX policy, then calls `genphy_config_aneg()`. Status reads update MDIX state before `genphy_read_status()`. Cable testing disables linking, starts CDIAG, polls for completion, then reports pair results and fault lengths through ethtool netlink helpers.

## Dependencies

The driver depends on phylib, MDIO MMD helpers, device properties, ethtool tunable and cable-test definitions, and generic PHY helpers such as `genphy_config_aneg`, `genphy_read_status`, `genphy_suspend`, and `genphy_resume`.

## Integration Points

Device-tree or firmware properties configure delays (`adi,rx-internal-delay-ps`, `adi,tx-internal-delay-ps`), RMII FIFO depth, output clock behavior, reference clock enablement, and common-mode impedance. Interrupt integration uses ADIN mask/status registers and calls `phy_trigger_machine()`.

## Risks

Clause 45 emulation only covers registers listed in `adin_clause45_mmd_map`; unsupported MMD access returns `-EINVAL`. Statistics are accumulated from counters that appear to latch on `ADIN1300_RX_ERR_CNT`, so missed or failed reads can skew results. Cable-test flow changes PHY state by disabling linking and starting diagnostics.

## Test/Build Signals

Build signal is `CONFIG_ADIN_PHY=m/y` producing `adin.o`. Runtime signals include successful probe for PHY IDs `0x0283bc20` and `0x0283bc30`, valid ethtool tunable round trips, interrupt-driven link changes, and cable-test reports for all four pairs.
