# Research: sources/linux/drivers/net/ethernet/ti/cpsw.h

## Purpose
`cpsw.h` is a small public CPSW helper header shared by the TI CPSW drivers. It provides MAC-address packing helpers and declarations for board/control-module integration used during PHY mode and MAC address setup.

## Important APIs/Data Structures
- `mac_hi(mac)` packs bytes 0 through 3 of an Ethernet address into the high source-address register format.
- `mac_lo(mac)` packs bytes 4 and 5 into the low source-address register format.
- `cpsw_phy_sel(struct device *dev, phy_interface_t phy_mode, int slave)` is declared when `CONFIG_TI_CPSW_PHY_SEL` is enabled and otherwise becomes an empty inline stub.
- `ti_cm_get_macid(struct device *dev, int slave, u8 *mac_addr)` declares a control-module MAC address lookup helper.

## Control Flow
- This header has no runtime control flow of its own.
- Callers use `mac_hi`/`mac_lo` in slave MAC programming, especially `cpsw_set_slave_mac`.
- Probe and slave-open paths call `ti_cm_get_macid` as a fallback when DT lacks a valid MAC address.
- Legacy slave-open code calls `cpsw_phy_sel` if a generic PHY object is unavailable, while switchdev-oriented code primarily uses `phy_set_mode_ext`.

## Dependencies
- Includes `<linux/if_ether.h>` for Ethernet address sizing/types and `<linux/phy.h>` for `phy_interface_t`.
- The optional `cpsw_phy_sel` implementation is controlled by `CONFIG_TI_CPSW_PHY_SEL` and lives outside this listed file set.
- `ti_cm_get_macid` is only declared here; its implementation is outside this listed file set.

## Integration Points
- `cpsw_priv.c` uses `mac_hi` and `mac_lo` to write `SA_HI` and `SA_LO` registers through `slave_write`.
- `cpsw.c` and `cpsw_new.c` use `ti_cm_get_macid` while parsing per-port device-tree nodes.
- `cpsw.c` uses the `cpsw_phy_sel` fallback to configure GMII/RMII/RGMII selection for older platforms.

## Risks
- `mac_hi`/`mac_lo` encode register byte order assumptions; any consumer expecting network-order integer layout would program the MAC incorrectly.
- The inline no-op `cpsw_phy_sel` means builds without `CONFIG_TI_CPSW_PHY_SEL` silently skip that hardware path, so callers must have another interface-mode mechanism or compatible hardware.
- `ti_cm_get_macid` is a hard dependency at link time for callers that include this header and use the symbol.

## Test/Build Signals
- Compile both with and without `CONFIG_TI_CPSW_PHY_SEL` to cover the real declaration and stub paths.
- Runtime MAC programming can be checked by validating that netdev MAC addresses match the slave source-address registers after `cpsw_set_slave_mac`.
- DT fallback behavior should be tested with missing `mac-address`/`local-mac-address` properties to verify `ti_cm_get_macid` handling.
