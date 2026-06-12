# Research: sources/linux/drivers/pci/controller/pci-host-generic.c

## Purpose
This file implements a generic firmware-initialized PCI host controller driver for CAM/ECAM systems and common DesignWare ECAM variants. It supplies OF match data that selects the appropriate ECAM ops and delegates probing/removal to `pci-host-common.c`.

## Important APIs and Data Structures
`gen_pci_cfg_cam_bus_ops` describes CAM-style config access with `bus_shift = 16`. `pci_dw_ecam_bus_ops` wraps generic ECAM ops with DesignWare-specific device filtering. `gen_pci_of_match` maps compatible strings to ECAM ops. The platform driver uses `pci_host_common_probe` and `pci_host_common_remove`.

## Control Flow
For generic CAM or ECAM compatibles, probe is handled by the common ECAM helper using the selected ops. For DesignWare ECAM compatibles, `pci_dw_ecam_map_bus()` rejects slot numbers greater than zero on the root bus to prevent phantom duplicated devices, then calls `pci_ecam_map_bus()` for valid accesses.

## Dependencies
The file depends on the PCI ECAM framework, generic PCI config read/write helpers, platform driver support, OF match data, and the local common host helper header.

## Integration Points
It binds to `pci-host-cam-generic`, `pci-host-ecam-generic`, `marvell,armada8k-pcie-ecam`, `socionext,synquacer-pcie-ecam`, and `snps,dw-pcie-ecam`. The common helper performs ECAM resource mapping and host bridge registration.

## Risks
The DesignWare filtering assumes only slot 0 is valid on the root bus; unusual hardware exposing multiple root-bus slots would be hidden. The generic driver assumes firmware already initialized controller-specific clocks, resets, address translation, and power.

## Test and Build Signals
Build signals include successful compilation with ECAM and common host helpers. Runtime signals include ECAM config reads/writes working for selected compatibles, absence of duplicated root-bus devices on DesignWare ECAM, and successful `pci_host_probe()` enumeration.
