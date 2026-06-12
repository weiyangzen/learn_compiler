# Research: sources/linux/drivers/net/pcs/pcs-mtk-lynxi.c

## Purpose
This file implements the MediaTek LynxI SGMII PCS helper using a regmap-backed register block.

## Important APIs/Data Structures
- `struct mtk_pcs_lynxi` stores regmap, device, analog register offset, current interface, phylink PCS, flags, and fwnode.
- `mtk_pcs_lynxi_ops` provides phylink callbacks for capabilities, state, config, AN restart, link-up, and disable.
- `mtk_pcs_lynxi_create()` validates hardware id/version and returns a phylink PCS.
- `mtk_pcs_lynxi_destroy()` drops the fwnode reference and frees state.

## Control Flow
Creation reads the PCS device id and version, allocates state, records regmap and fwnode, and advertises SGMII/1000BASE-X/2500BASE-X support. Configuration encodes advertisement, chooses SGMII versus BASE-X mode, handles in-band negotiation bits, powers down and resets the PHY when interface changes, applies polarity from firmware properties, sets line rate, writes link timer, updates advertisement and mode/BMCR, then powers the QPHY back up. Link-up forces speed/duplex when in-band negotiation is disabled.

## Dependencies
It depends on regmap, phylink, firmware-node properties, and PHY polarity helpers from `PHY_COMMON_PROPS`.

## Integration Points
MediaTek Ethernet MAC or switch drivers call the exported create/destroy functions to supply a PCS to phylink.

## Risks
Hardware programming is sequencing-sensitive: power down, reset, polarity, speed, timer, and power-up delays must remain ordered. Firmware polarity defaults and child `pcs` node handling can affect link stability.

## Test/Build Signals
Signals include id/version rejection, SGMII and BASE-X configuration, 2500BASE-X line-rate programming, polarity property handling, AN restart, forced link-up speed programming, and clean destroy with fwnode reference release.
