# Research: sources/linux/drivers/dma/dw-edma/dw-edma-pcie.c

## Purpose
- Implements the PCIe glue driver that instantiates the generic DesignWare eDMA core from PCI endpoint devices exposing Synopsys or Xilinx vendor-specific capabilities.
- Discovers register and linked-list/data memory regions, configures MSI/MSI-X vectors, and hands a populated `dw_edma_chip` to the common core.

## Important APIs/Data Structures
- `struct dw_edma_block` and `struct dw_edma_pcie_data` describe BAR/offset/size mappings for controller registers, per-channel linked-list memory, per-channel data windows, map format, IRQ count, and channel counts.
- Capability parsing helpers `dw_edma_pcie_get_synopsys_dma_data()` and `dw_edma_pcie_get_xilinx_dma_data()` refine the default region layout from PCIe VSEC metadata.
- Transport hooks are provided through `dw_edma_pcie_irq_vector()` and `dw_edma_pcie_address()`, exported via `dw_edma_pcie_plat_ops`.
- Main lifecycle entry points are `dw_edma_pcie_probe()` and `dw_edma_pcie_remove()`.

## Control Flow
- Probe enables the PCI function, clones the template `dw_edma_pcie_data`, and optionally rewrites it from VSEC information exposed by Synopsys or Xilinx hardware.
- For Xilinx MDB devices, the probe path may detect missing device-side linked-list memory and force the HDMA non-LL mode fallback.
- The driver builds a BAR mask covering controller, LL, and data regions, maps all needed BARs, allocates MSI/MSI-X vectors, fills `struct dw_edma_chip`, and computes physical addresses for each per-channel region.
- Once the chip description is complete, `dw_edma_probe()` is called to start the generic core; remove performs the inverse by calling `dw_edma_remove()` and freeing PCI IRQ vectors.

## Dependencies
- Depends on PCI core APIs, MSI support, VSEC parsing helpers, BAR mapping helpers, and the public eDMA chip contract in `<linux/dma/edma.h>`.
- Relies on the common core in `dw-edma-core.c` for DMA Engine registration and transfer handling.
- Uses architecture PCI address translation through `pcibios_resource_to_bus()` for remote address programming.

## Integration Points
- Bridges PCI enumeration to the common `dw_edma_probe()` entry point by filling register base, LL/data regions, channel counts, IRQ vectors, and transport ops.
- Supports both Synopsys EDDA devices and Xilinx MDB-style HDMA variants via the PCI ID table and capability parsing.
- The non-LL flag set here directly changes runtime behavior in the HDMA backend and core transfer builder.

## Risks
- Region discovery is capability-driven; malformed or partial VSEC data can yield valid-looking but incorrect BAR/offset mappings.
- The Xilinx path has a hardware-specific fallback when no device memory offset is exposed; this avoids total failure but changes transfer mode semantics substantially.
- BAR mask construction and per-channel region loops depend on channel counts derived from both template data and VSEC limits, so off-by-one errors would affect MMIO safety.
- The driver assumes MSI/MSI-X is available and treats lack of enabled PCI MSI as fatal, which is correct for this design but narrows deployment flexibility.

## Test/Build Signals
- Build success confirms the driver still matches PCI, MSI, and eDMA core interfaces.
- Runtime probe logs and `pci_dbg()` output provide visibility into detected map format, region layout, channel counts, and IRQ counts.
- Good regressions include both Synopsys and Xilinx IDs, VSEC-present and fallback layouts, MSI-X allocation, and non-LL HDMA mode on devices without valid LL memory.
