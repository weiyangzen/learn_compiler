# Research: sources/linux/drivers/net/ethernet/freescale/fsl_pq_mdio.c

## Purpose
Implements a Freescale PowerQUICC MDIO bus driver for Gianfar/eTSEC/UCC/FMan-style MDIO nodes, including MIIM read/write/reset, TBI PHY address setup, and QE UCC MII-master mux configuration.

## Important APIs/data structures
Register layouts are `struct fsl_pq_mii` and `struct fsl_pq_mdio`. `struct fsl_pq_mdio_priv` stores mapped base and MIIM register pointer. `struct fsl_pq_mdio_data` describes per-compatible MII offset, optional TBIPA locator, and optional UCC configuration callback. Main operations are `fsl_pq_mdio_read()`, `fsl_pq_mdio_write()`, and `fsl_pq_mdio_reset()`.

## Control flow
Probe matches per-device data, allocates an MDIO bus with private storage, maps the register resource, applies the compatible-specific MII offset, optionally finds a child `tbi-phy` and writes TBIPA, optionally configures QE UCC muxing, then registers the bus with `of_mdiobus_register()`. Read/write set `miimadd`, issue command/data, and poll `miimind` for busy/not-valid state. Reset toggles `miimcfg`, sets the management clock divider, and waits for idle under the MDIO lock. Remove unregisters, unmaps, and frees the bus.

## Dependencies
Depends on Linux MDIO, OF address/MDIO APIs, platform driver infrastructure, big-endian MMIO accessors, `gianfar.h`, and optionally UCC QE helpers when `CONFIG_UCC_GETH` is enabled.

## Integration points
Supports compatible strings for Gianfar, eTSEC2, UCC, and FMan MDIO nodes. PHY devices registered here are used by Ethernet MAC drivers through standard MDIO/phylib/phylink paths.

## Risks
Per-compatible offsets and TBIPA address derivation are hardware-specific and easy to miscompute. Error cleanup uses direct `kfree(new_bus)` instead of `mdiobus_free()` in the probe failure path, which is a maintenance concern. UCC mux discovery scans device tree by address and assumes one QE MDIO node.

## Test/build signals
Build signals depend on enabled Gianfar/UCC conditionals. Runtime signals include successful MDIO bus registration, no reset timeout, correct PHY enumeration, and working TBI PHY addressing where applicable.
