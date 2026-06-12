# Research: sources/linux/arch/mips/include/asm/octeon/pci-octeon.h

## Purpose
`pci-octeon.h` defines Octeon-specific PCI/PCIe DMA and BAR mapping constants plus a few global hooks used by the MIPS PCI layer and Octeon DMA mapping code.

## Important APIs/data structures
- BAR address constants:
  - `CVMX_PCIE_BAR1_PHYS_BASE` / `SIZE`
  - `CVMX_PCIE_BAR1_RC_BASE`
  - `OCTEON_BAR2_PCI_ADDRESS`
- `octeon_pcibios_map_irq` is an externally supplied function pointer used by the generic `pcibios_map_irq()` wrapper.
- `octeon_bar1_pci_phys` exports the base of PCI BAR1-mapped memory for non-PCIe setups.
- `enum octeon_dma_bar_type` classifies the DMA mapping scheme (`SMALL`, `BIG`, `PCIE`, `PCIE2`).
- `octeon_dma_bar_type` and `octeon_pci_dma_init()` connect this header to the DMA subsystem.

## Control flow
- No inline logic is present; the runtime flow is driven by platform initialization selecting an IRQ mapper and DMA BAR type, then calling into DMA setup code.
- The constants define address windows used by that runtime code.

## Dependencies
- Includes `<linux/pci.h>`.
- Consumed alongside generic MIPS PCI APIs and Octeon DMA mapping code.

## Integration points
- Used by `pci-octeon.c` for interrupt mapping and by `dma-octeon.c` for DMA address translation policy.
- Bridges Octeon-specific BAR layout knowledge into generic PCI enablement code.

## Risks
- BAR/DMA constants are architecture-critical; mistakes lead to broken DMA or overlapping address windows.
- The function-pointer IRQ hook makes behavior mutable at runtime, which is flexible but easy to misconfigure.

## Test/build signals
- Header-only constants and declarations.
- Functional verification would require PCI/PCIe probing and DMA traffic on Octeon hardware; none was performed here.
