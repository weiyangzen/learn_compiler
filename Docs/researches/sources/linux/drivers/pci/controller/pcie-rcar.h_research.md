# Research: sources/linux/drivers/pci/controller/pcie-rcar.h

## Purpose
This header defines the shared register map, bit fields, constants, base data structure, and helper prototypes for Renesas R-Car PCIe controller code.

## Important APIs/Data Structures
`struct rcar_pcie` contains the Linux device and MMIO base shared by R-Car helpers and host code. Register macros cover config access (`PCIECAR`, `PCIECCTLR`, `PCIECDR`), link state (`PCIETCTLR`, `PCIETSTR`, `MACSR`, `MACCTLR`), MSI (`PCIEMSIFR`, `PCIEMSIALR`, `PCIEMSIAUR`, `PCIEMSIIER`), inbound/outbound windows (`PCIELAR`, `PCIELAMR`, `PCIEPALR`, `PCIEPAMR`, `PCIEPTCTLR`), and PHY programming for H1/Gen2. `INT_PCI_MSI_NR`, `RCAR_PCI_MAX_RESOURCES`, and `MAX_NR_INBOUND_MAPS` constrain MSI and address translation resources.

## Control Flow
The header does not execute control flow, but it defines the symbolic contract used by `pcie-rcar.c` and `pcie-rcar-host.c`. Callers use `RCAR_PCI_ACCESS_READ/WRITE` to select config transaction type and `RCONF`/`REXPCAP`/similar macros to access the root port's local config capability space.

## Dependencies
The header assumes Linux bit macros such as `BIT()` and `GENMASK()` and PCI/resource types included by its consumers. It is tightly coupled to the R-Car PCIe hardware register layout.

## Integration Points
The common helper implementation includes this header, and the host driver relies on it for every hardware operation. The prototypes expose shared helpers for register access, polling, and address-window setup.

## Risks
Incorrect register offsets or bit masks would affect both host and endpoint users because this is the shared source of truth. Duplicate concepts such as config capability aliases must remain aligned with hardware documentation. The fixed MSI/vector and inbound-window limits may not apply to future R-Car variants without new definitions.

## Test/Build Signals
Build failures appear as undefined register or helper references in R-Car source files. Runtime confidence comes from successful root-port enumeration, link speed reporting, MSI delivery, and correct resource translation using the register fields defined here.
