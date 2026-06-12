# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/Makefile

## Purpose
Defines how the `fs_enet` driver and optional MDIO providers are assembled from source objects.

## Important APIs/data structures
`obj-$(CONFIG_FS_ENET) += fs_enet.o` builds the common module. `fs_enet-objs` always includes `fs_enet-main.o` and conditionally includes `mac-fec.o`, `mac-fcc.o`, or `mac-scc.o`. Separate objects `mii-fec.o` and `mii-bitbang.o` are controlled by MDIO Kconfig symbols.

## Control flow
There is no runtime control flow. Build-time conditionals decide which backend ops and MDIO drivers are present.

## Dependencies
Consumes Kconfig symbols from the adjacent `Kconfig`. The source objects depend on Linux netdev, phylink, MDIO, CPM, and FEC headers depending on selected backends.

## Integration points
The common driver in `fs_enet-main.c` references `fs_fec_ops`, `fs_fcc_ops`, or `fs_scc_ops` only when the corresponding Kconfig symbols are enabled. The MDIO providers build independently so device tree MDIO nodes can register PHY buses.

## Risks
Backend object selection must match OF match entries guarded in `fs_enet-main.c`; otherwise unresolved symbols or missing compatible support can occur. MDIO object selection is not automatically tied to MAC backend selection.

## Test/build signals
Build signal is `fs_enet.o` linking with the expected backend objects for the configured platform. Runtime signal is module/platform drivers registering for the selected MAC and MDIO compatible strings.
