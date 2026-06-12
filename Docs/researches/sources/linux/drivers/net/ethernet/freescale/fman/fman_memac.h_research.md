# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_memac.h

## Purpose
This header exposes the mEMAC initialization entry point to the FMan Ethernet stack. It provides the public contract for binding a `mac_device` to the mEMAC implementation.

## Important APIs/Data Structures
The sole API is `memac_initialization(struct mac_device *mac_dev, struct device_node *mac_node, struct fman_mac_params *params)`. It includes `fman_mac.h` for shared MAC parameters and exceptions, plus networking/PHY headers needed by mEMAC users.

## Control Flow
The header has no runtime control flow. Its declared initializer is called by higher-level MAC probing code, and the implementation fills callbacks, PCS/SerDes state, phylink capabilities, and private mEMAC state on the supplied `mac_device`.

## Dependencies
It depends on shared FMan MAC definitions, `<linux/netdevice.h>`, and `<linux/phy_fixed.h>`. The function signature also depends on device-tree and MAC-device types supplied by surrounding includes.

## Integration Points
The header is parallel to `fman_dtsec.h`, allowing common MAC probe code to select mEMAC or dTSEC initialization based on hardware type. `struct fman_mac_params` carries the FMan handle and exception callbacks into the concrete implementation.

## Risks
The header exposes only initialization, so teardown and error-cleanup behavior are implicit in the implementation. Broad included headers can hide missing declarations in consumers and slightly increase compile-time coupling.

## Test/Build Signals
Build signals are successful inclusion by MAC probe code and signature agreement with `fman_memac.c`. Runtime signals include successful mEMAC probe, populated phylink capabilities, and installed `mac_device` operations.
