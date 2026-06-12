# Research: sources/linux/drivers/net/ethernet/apm/xgene/Makefile

## Purpose
- This Makefile defines the object composition for the original APM X-Gene Ethernet driver.
- It links hardware, SGMAC, XGMAC, main netdev, ring2, ethtool, and classifier modules into one driver object.

## Important APIs/Data Structures
- `xgene-enet-objs` includes `xgene_enet_hw.o`, `xgene_enet_sgmac.o`, `xgene_enet_xgmac.o`, `xgene_enet_main.o`, `xgene_enet_ring2.o`, `xgene_enet_ethtool.o`, and `xgene_enet_cle.o`.
- `obj-$(CONFIG_NET_XGENE) += xgene-enet.o` publishes the combined driver to Kbuild.

## Control Flow
- When `CONFIG_NET_XGENE` is enabled, Kbuild compiles each object and links them into `xgene-enet.o`.
- Runtime entry comes from `xgene_enet_main.o`; the other objects satisfy ops tables and helper references selected by PHY mode and SoC generation.

## Dependencies
- Depends on all listed source files and their shared headers being in sync.
- Activated by the parent APM Makefile through `CONFIG_NET_XGENE`.

## Integration Points
- Collects the driver's layered architecture: main lifecycle, generic hardware access, alternate MAC implementations, ring manager variants, classifier/RSS setup, and ethtool support.
- Ensures exported ops tables such as `xgene_gmac_ops`, `xgene_sgmac_ops`, `xgene_xgmac_ops`, `xgene_ring2_ops`, and `xgene_cle3in_ops` are linked into the same module.

## Risks
- Omitting any object can produce unresolved ops-table references or remove support for a PHY mode.
- Adding a new hardware variant requires both code and Makefile updates to become part of the built driver.

## Test/Build Signals
- Build signal is successful link of `xgene-enet.o` from the seven listed objects.
- Runtime signal is platform probe selecting ops from those objects without missing-symbol failures.
