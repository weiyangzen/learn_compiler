# Research: sources/linux/drivers/pci/controller/pcie-xilinx-common.h

## Purpose
This header defines shared interrupt bit numbers for newer Xilinx PCIe host controller drivers. It lets CPM and PL DMA variants construct interrupt masks and cause tables from common symbolic names.

## Important APIs/Data Structures
The file contains `XILINX_PCIE_INTR_*` macros for link-down, hot reset, config timeouts, AER severities, poison/PME events, INTx, MSI/PM PME, slave/master errors, and PCIe completion timeout. There are no structs or functions.

## Control Flow
There is no executable control flow. Consumers use `BIT(XILINX_PCIE_INTR_*)` or table indices to map hardware interrupt bits to Linux IRQ domains and diagnostic messages.

## Dependencies
The header includes PCI, PCI ECAM, and platform-device headers because its consumers are PCI host drivers; the macro definitions themselves only require integer constants.

## Integration Points
`pcie-xilinx-cpm.c` and `pcie-xilinx-dma-pl.c` include this header and use the symbols in `IMR()` macros, event-domain mappings, and interrupt cause tables. The legacy `pcie-xilinx.c` keeps its own bit masks and does not include this header.

## Risks
Some bit positions intentionally overlap by hardware variant, such as `PM_PME_RCVD` and `MSI` at bit 17. Consumers must know whether bit 17 represents MSI or a power-management event for that controller. Renumbering a macro would break event-domain hwirq values and mask construction in multiple drivers.

## Test/Build Signals
Compile coverage comes from CPM and PL DMA drivers. Runtime confidence comes from correct diagnostic messages and event dispatch for each interrupt bit on supported Xilinx hardware.
