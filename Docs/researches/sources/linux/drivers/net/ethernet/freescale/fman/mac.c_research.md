# Research: sources/linux/drivers/net/ethernet/freescale/fman/mac.c

## Purpose
Implements the generic FMan MAC platform driver that discovers MAC nodes, binds them to a parent FMan and two FMan ports, initializes the MAC-type-specific backend, and creates the DPAA Ethernet platform device.

## Important APIs/data structures
`struct mac_priv_s` stores the bound FMan handle, MAC cell index, and created Ethernet platform device. `struct mac_address` supports multicast hash programming in `fman_set_multi()`. The `mac_match` table maps compatibles to `dtsec_initialization`, `tgec_initialization`, or `memac_initialization`.

## Control flow
Probe allocates `mac_device` and private state, finds the parent FMan platform device, reads FMan and MAC `cell-index` values, binds the FMan, maps the MAC register resource, reads the MAC address, parses exactly two `fsl,fman-ports` phandles, binds each port, reads PHY mode with SGMII fallback, fills `fman_mac_params`, calls the selected backend initializer, then creates the DPAA Ethernet child via `dpaa_eth_add_device()`. Remove releases port/FMan device references and unregisters the Ethernet platform device.

## Dependencies
Depends on Linux OF/platform APIs, PHY/phylink headers, FMan core binding, FMan port API, and MAC backends declared in `fman_dtsec.h`, `fman_tgec.h`, and `fman_memac.h`.

## Integration points
It is the bridge between device tree MAC nodes and the DPAA Ethernet netdev driver. Backend initialization populates callbacks in `struct mac_device`; `dpaa_eth_add_device()` consumes `dpaa_eth_data`.

## Risks
Reference counting is manual around OF devices and bound FMan/port devices. Probe requires exactly two port phandles. Missing PHY mode silently defaults to SGMII, which may hide device tree mistakes. Backend init failure must unwind port/FMan references correctly.

## Test/build signals
Build signal is platform-driver registration through `builtin_platform_driver()`. Runtime signals include successful MAC address logging, backend version logs, and creation of the DPAA Ethernet platform device.
