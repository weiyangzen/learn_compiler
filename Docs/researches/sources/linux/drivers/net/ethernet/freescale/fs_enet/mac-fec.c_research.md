# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/mac-fec.c

## Purpose
Implements the `fs_ops` backend for FEC Ethernet controllers used by `fs_enet`, including FEC register setup, descriptor memory allocation, multicast hash filtering, interrupt/NAPI control, link restart, stop, and register dump support.

## Important APIs/data structures
Exports `const struct fs_ops fs_fec_ops`. Uses `struct fec` register layout from `fs_enet.h`, FEC constants from `fec.h`, `struct fec_info` from the MDIO bus private data, and `fep->fec` private state for register base and multicast hash words.

## Control flow
`setup_data()` initializes FEC platform data and event masks. `allocate_bd()` allocates coherent descriptor memory. `restart()` resets FEC, writes station address, hash tables, max receive buffer size, descriptor bases, endian/function-code settings, MII speed from the attached MDIO bus, interrupt state, MII/RMII mode, duplex settings, multicast/promiscuous state, interrupt mask, enable bits, and Rx descriptor activation. Stop performs graceful transmit stop, masks interrupts, disables Ethernet, and cleans descriptors. NAPI helpers acknowledge/mask events and kick Rx/Tx descriptor-active registers.

## Dependencies
Depends on `fs_enet.h`, `fec.h`, Linux DMA/netdev APIs, MDIO bus private data supplied by `mii-fec.c`, and phylink-driven speed/duplex state from the common driver.

## Integration points
Selected for FEC compatible strings in `fs_enet-main.c` when `CONFIG_FS_ENET_HAS_FEC` is enabled. Shares FEC register definitions with `mii-fec.c`.

## Risks
`restart()` assumes `dev->phydev->mdio.bus->priv` is a valid `struct fec_info`; MDIO mismatch can break setup. MPC5121 and non-MPC5121 register layouts diverge under preprocessor guards. Reset and graceful-stop loops can timeout.

## Test/build signals
Build signal is linking `fs_fec_ops`. Runtime signals include successful FEC reset, valid MII speed programming, Tx/Rx descriptor activation, and absence of graceful stop warnings.
