# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence.h

## Purpose
This is the central Cadence PCIe public header. It defines the shared controller, root-complex, endpoint, operation, and register-access interfaces used by all Cadence PCIe source files in this group.

## Important APIs and Data Structures
Key types are `enum cdns_pcie_rp_bar`, `struct cdns_pcie_rp_ib_bar`, `enum cdns_pcie_reg_bank`, `struct cdns_pcie_ops`, `struct cdns_plat_pcie_of_data`, `struct cdns_pcie`, `struct cdns_pcie_rc`, `struct cdns_pcie_epf`, and `struct cdns_pcie_ep`. Inline helpers provide LGA and HPA register reads/writes, sized config access, root-port config access, HPA root-port access, endpoint function config access, and operation dispatch for start/stop/link-up.

## Control Flow
The header has inline dispatch paths rather than standalone runtime flow. Register-bank offset selection maps logical HPA banks to per-platform offsets. Sized read/write helpers align sub-dword config accesses and warn on unaligned use. Conditional stubs under `CONFIG_PCIE_CADENCE_HOST` and `CONFIG_PCIE_CADENCE_EP` allow wrappers to compile when host or endpoint support is disabled.

## Dependencies
It includes Linux PCI, PCI endpoint function, PHY, module, and kernel headers, plus both LGA and HPA register definition headers. It depends on build-time Kconfig symbols to expose real host/endpoint prototypes or no-op stubs.

## Integration Points
Every Cadence C file in this group includes this header. Platform wrappers fill `struct cdns_pcie` and quirk fields; host/endpoint libraries consume them. HPA platforms use `cdns_pcie_reg_offsets` with HPA bank accessors.

## Risks
The header is the ABI between Cadence wrappers and common libraries; field changes have broad effects. The HPA bank offset pointer must be initialized before HPA accessors are used. The fallback `cdns_pcie_link_up()` returns true when no callback exists, so wrappers without link callbacks may skip real link validation. The stub prototypes can hide missing Kconfig enablement by returning success.

## Test and Build Signals
Build all Cadence host, endpoint, HPA, and platform variants to catch interface drift. Runtime signals include successful wrapper probes, correct HPA banked access, sized config accesses, and host/endpoint setup under different Kconfig combinations.
