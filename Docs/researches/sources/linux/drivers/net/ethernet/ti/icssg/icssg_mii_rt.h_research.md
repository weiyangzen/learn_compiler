# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_mii_rt.h

## Purpose
`icssg_mii_rt.h` defines PRUSS MII_RT and ICSSG MII_G_RT register offsets, bit masks, speed encodings, mode constants, and helper prototypes for the ICSSG Ethernet driver.

## Important APIs and Data Structures
The header defines register offsets such as `PRUSS_MII_RT_RXCFG0`, `PRUSS_MII_RT_TXCFG0`, `PRUSS_MII_RT_TX_IPG0`, `PRUSS_MII_RT_RX_FRMS0`, `ICSSG_CFG_OFFSET`, and `RGMII_CFG_OFFSET`. It defines bit masks for RX/TX configuration, frame-size fields, MII mode fields, RGMII speed/full-duplex/in-band/gigabit fields, and `enum mii_mode`.

Function prototypes mirror `icssg_mii_cfg.c`: IPG/MTU update, RGMII config update, bitfield read, speed read, full-duplex read, and interface-mode selection.

## Control Flow
The header has no executable control flow. Its constants determine which registers `icssg_mii_cfg.c`, `icssg_config.c`, and link-adjust code write while bringing ports up, changing link speed, or setting MTU.

## Dependencies
It includes kernel Ethernet and PHY headers for `VLAN_ETH_FRAME_LEN`, `ETH_FCS_LEN`, and `phy_interface_t`. It forward-declares `struct regmap` and `struct prueth_emac`.

## Integration Points
Configuration code uses TX/RX bit definitions to build MII defaults. Link code uses RGMII speed and duplex bits. SR1 command code reads these fields to encode firmware pstate speed/duplex commands. The switch map and PRUETH headers use related constants to keep firmware memory layout and MII state consistent.

## Risks
These constants are hardware ABI values. Incorrect masks or shifts can silently misconfigure link mode, speed, duplex, frame-size limits, or TX muxing. Some comments are revision-specific, such as `TX_IPG_WIRE_CLK_EN` for SR2 onwards, so callers must select the right path for SR1 versus newer hardware.

## Test and Build Signals
Build signals are successful compilation of all ICSSG files that include the header. Runtime validation includes link negotiation, MII versus RGMII mode behavior, MTU acceptance, SR1 speed command correctness, and packet counters under different speeds and duplex modes.
