# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/Kconfig

## Purpose
Defines configuration symbols for the legacy Freescale `fs_enet` Ethernet driver, its supported MAC engine variants, and its MDIO providers.

## Important APIs/data structures
Key symbols are `FS_ENET`, `FS_ENET_MPC5121_FEC`, `FS_ENET_HAS_SCC`, `FS_ENET_HAS_FCC`, `FS_ENET_HAS_FEC`, `FS_ENET_MDIO_FEC`, and `FS_ENET_MDIO_FCC`. These symbols select which objects and code paths are compiled.

## Control flow
Kconfig dependencies gate driver availability by architecture/platform capabilities. `FS_ENET` depends on `OF` and selected CPM/FEC capabilities. Feature symbols are boolean selectors rather than runtime code.

## Dependencies
Depends on platform symbols such as `CPM1`, `CPM2`, `PPC_MPC512x`, `PPC_MPC512x`, and MDIO/PHY infrastructure indirectly through the source files it enables.

## Integration points
The Makefile consumes these symbols to build `fs_enet.o`, `mii-fec.o`, and `mii-bitbang.o`. Source files use `CONFIG_FS_ENET_HAS_*` to expose OF match entries and backend ops.

## Risks
Incorrect symbol selection can compile a common driver without the backend matching the device tree. MDIO options are separate from MAC options, so a MAC may probe without its expected MDIO bus provider.

## Test/build signals
Build signals are expected object inclusion for the selected symbols and successful OF match coverage for the target platform. Runtime signal is matching compatible strings in `fs_enet-main.c` and MDIO provider files.
