# Research: sources/linux/include/linux/pcie-dwc.h

## Purpose
Defines a small shared DesignWare PCIe helper for vendor-specific extended capability identification, specifically the RASDES VSEC ID table used by DesignWare PCIe integrations.

## Important APIs/Data Structures
`struct dwc_pcie_vsec_id` stores a PCI vendor ID, vendor-specific capability ID, and VSEC revision. `dwc_pcie_rasdes_vsec_ids[]` is a sentinel-terminated static constant table with entries for Alibaba, Ampere, Qualcomm, Rockchip, and Samsung, all using VSEC ID `0x02` and revision `0x4`.

## Control Flow
There are no functions. Consumer code iterates the table until the zero sentinel and compares a device vendor plus VSEC ID/revision against entries. The comment notes that VSEC IDs are vendor-scoped, so the same VSEC ID can mean different things for different vendors.

## Dependencies
Includes `linux/pci_ids.h` for the vendor constants. It relies on fixed-width integer types being available through normal kernel include chains.

## Integration Points
DesignWare PCIe controller or endpoint support can include this header when discovering RASDES vendor-specific capabilities in PCIe config space. It integrates with PCI VSEC scanning APIs declared in `pci.h`, such as `pci_find_vsec_capability()`, through matching constants rather than direct function calls.

## Risks
The table is declared `static const` in a header, so each translation unit gets its own copy. That is acceptable for this tiny table but should not grow unchecked. Matching VSEC IDs without vendor qualification is unsafe because IDs are vendor-defined. Missing sentinel handling in consumers would overrun the table.

## Test/Build Signals
Compile tests should include this header from a DesignWare PCIe user and verify all referenced vendor IDs exist in `pci_ids.h`. Functional tests should cover table lookup for each listed vendor, a wrong revision, an unknown vendor, and sentinel termination.
