# Research: sources/linux/include/linux/fsl/edac.h

## Purpose
`edac.h` provides Freescale EDAC platform data for PCI error detection/correction support.

## Important APIs/Data Structures
The only data structure is `struct mpc85xx_edac_pci_plat_data`, which carries a `struct device_node *of_node` for the associated device tree node.

## Control Flow
There is no runtime control flow in the header. Platform setup passes this data to EDAC PCI code so the driver can locate hardware description data.

## Dependencies
It forward-relies on `struct device_node` being known to users or included from device-tree headers.

## Integration Points
MPC85xx EDAC PCI platform code and device-tree-based platform registration use this small structure.

## Risks
The only meaningful risk is stale or missing `of_node`, which would prevent the EDAC driver from finding hardware configuration.

## Test/Build Signals
Build coverage from MPC85xx EDAC users and platform registration is the primary signal. Runtime validation includes successful EDAC probe with a device-tree node.
