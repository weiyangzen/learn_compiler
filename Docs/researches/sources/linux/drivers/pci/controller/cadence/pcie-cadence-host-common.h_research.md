# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence-host-common.h

## Purpose
This header publishes the shared Cadence root-complex helper interface used by both legacy LGA and HPA host drivers.

## Important APIs and Data Structures
It declares external `bar_max_size[]`, callback types `cdns_pcie_host_bar_ib_cfg` for inbound BAR configuration and `cdns_pcie_linkup_func` for link polling, plus prototypes for link wait/retrain, root-port start, inbound BAR selection, DMA-range sorting, BAR configuration, and DMA-range mapping.

## Control Flow
The header itself has no runtime control flow, but it defines the call contract: host implementations provide a low-level inbound BAR callback, common code chooses and splits ranges, and link setup passes a hardware-specific link-up function through common wait/retrain helpers.

## Dependencies
It includes Linux kernel and PCI headers and depends on `struct cdns_pcie`, `struct cdns_pcie_rc`, and `enum cdns_pcie_rp_bar` from `pcie-cadence.h`, which must be included by C files before or alongside this header.

## Integration Points
The LGA host driver exports `cdns_pcie_host_bar_ib_config()` and uses the rest of the declarations. The HPA host driver consumes the common mapping helpers with its own static inbound BAR callback. Platform wrappers only see these helpers indirectly through the host setup routines.

## Risks
Prototype drift between this header and implementations would break both Cadence host variants. The callback abstraction assumes all host variants can express inbound windows in the same `bar/cpu_addr/size/flags` shape, which may need extension for future hardware with different constraints.

## Test and Build Signals
Compile coverage of both `pcie-cadence-host.c` and `pcie-cadence-host-hpa.c` validates this header. There are no standalone runtime tests for the header; behavioral signals come from host link setup and DMA-range mapping tests.
