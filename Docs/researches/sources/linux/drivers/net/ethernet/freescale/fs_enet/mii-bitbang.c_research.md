# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/mii-bitbang.c

## Purpose
Provides a CPM2 bitbanged MDIO platform driver for fs_enet systems whose MDIO/MDC pins are controlled through memory-mapped GPIO-like port registers.

## Important APIs/data structures
`struct bb_info` embeds `struct mdiobb_ctrl` and stores direction/data register pointers plus MDIO/MDC bit masks. `bb_ops` implements `set_mdc`, `set_mdio_dir`, `set_mdio_data`, and `get_mdio_data` for Linux `mdio-bitbang`.

## Control flow
Probe allocates `bb_info`, creates a bitbang MDIO bus with `alloc_mdio_bitbang()`, initializes it from device tree, sets all PHYs masked initially, and registers the bus with `of_mdiobus_register()`. Initialization maps the register resource, reads `fsl,mdio-pin` and `fsl,mdc-pin`, derives masks as `1 << (31 - pin)`, and sets `bus->id`. Remove unregisters the bus, frees bitbang state, unmaps registers, and frees private data.

## Dependencies
Depends on Linux MDIO bitbang framework, OF address/MDIO APIs, platform driver infrastructure, and big-endian register accessors.

## Integration points
Registers MDIO buses for compatible `fsl,cpm2-mdio-bitbang`, which phylink/PHY code can use for fs_enet MAC nodes.

## Risks
The file comments that there is no global synchronization for shared GPIO ports, so concurrent users could race pin updates. Device tree must provide valid pin properties and a large enough register resource. `new_bus->phy_mask = ~0` can hide auto-scanning expectations.

## Test/build signals
Runtime signals include successful MDIO bus registration, visible PHY child registration from device tree, and correct MDIO read/write waveforms through PHY access.
