# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_mii_cfg.c

## Purpose
`icssg_mii_cfg.c` provides small register helpers for MII_RT and MII_G_RT configuration: inter-packet gap, maximum RX frame size, RGMII speed/duplex flags, MII/RGMII interface selection, and reading negotiated RGMII bitfields.

## Important APIs and Data Structures
Exported or shared functions are `icssg_mii_update_ipg()`, `icssg_mii_update_mtu()`, `icssg_update_rgmii_cfg()`, `icssg_miig_set_interface_mode()`, `icssg_rgmii_cfg_get_bitfield()`, `icssg_rgmii_get_speed()`, and `icssg_rgmii_get_fullduplex()`.

The file operates on `struct regmap *mii_rt` and `struct regmap *miig_rt`, `struct prueth_emac`, `phy_interface_t`, and constants from `icssg_mii_rt.h`.

## Control Flow
IPG updates write slice-specific TX IPG registers. For MII1, the helper preserves and restores TX IPG0 around writing TX IPG1, reflecting a hardware access quirk. MTU programming adds Ethernet header and FCS length, then writes the max-frame field for the selected slice.

`icssg_update_rgmii_cfg()` derives register masks from slice, sets gigabit enable only for 1G, enables in-band mode only for 10M RGMII, and sets full-duplex bits when negotiated duplex is full. `icssg_miig_set_interface_mode()` writes MII or RGMII mode into the global ICSSG config field. The get helpers read and shift speed or full-duplex bitfields for SR1 firmware command construction.

## Dependencies
The file depends on `regmap`, kernel PHY interface helpers, Ethernet length constants, MII/MII_G register definitions, and `prueth_emac_slice()` from `icssg_prueth.h`.

## Integration Points
`icssg_config.c` calls IPG, RGMII, and interface-mode helpers during firmware setup. `icssg_prueth.c` and `icssg_prueth_sr1.c` call the RGMII/IPG helpers on PHY link changes and MTU setup. SR1 speed command construction uses `icssg_rgmii_get_speed()` and `icssg_rgmii_get_fullduplex()`.

## Risks
The MII1 IPG write path depends on preserving TX_IPG0 correctly; hardware behavior could change across revisions. MTU uses `ndev->max_mtu` in callers, not necessarily current MTU, so packet-size programming should be validated against intended behavior. RGMII in-band enable is limited to 10M RGMII; incorrect PHY mode normalization upstream can misprogram link behavior.

## Test and Build Signals
Runtime signals include correct link operation at 10/100/1000 Mbps, expected max-frame acceptance, and absence of TX underrun/IPG-related errors. SR1 tests should verify speed/duplex command values after link changes because they are derived from these register bitfields.
