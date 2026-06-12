# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/Makefile

## Purpose
- This Makefile defines the object composition for the APM X-Gene Ethernet v2 driver.
- It turns the v2 source modules into one Kbuild target controlled by `CONFIG_NET_XGENE_V2`.

## Important APIs/Data Structures
- `xgene-enet-v2-objs` is composed of `main.o`, `mac.o`, `enet.o`, `ring.o`, `mdio.o`, and `ethtool.o`.
- `obj-$(CONFIG_NET_XGENE_V2) += xgene-enet-v2.o` publishes the final driver object to Kbuild.

## Control Flow
- Kbuild compiles each listed translation unit and links them into `xgene-enet-v2.o` when the config symbol is enabled.
- Runtime entry is in `main.o` through the platform driver, while helper objects satisfy MAC, port, ring, MDIO, and ethtool references.

## Dependencies
- Depends on all listed source files exporting the symbols used across `main.h` and sibling headers.
- Relies on kernel module/built-in link ordering to resolve intra-driver calls.

## Integration Points
- Collects the v2 driver's netdev lifecycle, hardware reset, descriptor, PHY MDIO, MAC, and ethtool modules into one unit.
- Is activated by the vendor parent Makefile through `CONFIG_NET_XGENE_V2`.

## Risks
- Omitting a listed helper object would leave unresolved references such as `xge_mac_init()`, `xge_port_reset()`, `xge_mdio_config()`, or `xge_set_ethtool_ops()`.
- Adding source files without updating this list would make new code unreachable from the built driver.

## Test/Build Signals
- Build signal is successful linking of `xgene-enet-v2.o` from exactly the six listed objects.
- There are no direct tests in this file; validation comes from Kbuild and module load/probe behavior.
